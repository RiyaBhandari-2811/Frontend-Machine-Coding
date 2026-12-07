# Real-Time Frontend System Design

## Table of Contents
1. What Is a Real-Time Application?
2. The Stale Data Problem
3. Comparing Communication Approaches
4. Short Polling
5. Long Polling
6. Server-Sent Events
7. WebSockets
8. Stock Dashboard Design
9. Reliability, Security, and Scaling
10. Interview Questions
11. [Pub/Sub for Real-Time Applications](#11-pubsub-for-real-time-applications)
12. [Live Chat System Design](#12-live-chat-system-design)
13. [Scaling, Failures, and Edge-Case Questions](#13-scaling-failures-and-edge-case-questions)

---

## 1. What Is a Real-Time Application?

A real-time application delivers updates quickly enough for its product requirements. A trading screen, collaborative editor, chat, or job-progress display may each have a different acceptable delay. Start by asking: how stale can the UI be, how frequently does data change, how many users are connected, and does the client also need to send frequent updates?

Real-time does not automatically mean WebSocket. A dashboard that can tolerate several seconds of delay may work well with polling; a one-way stream may use Server-Sent Events (SSE); an interactive collaboration tool may need a bidirectional connection.

## 2. The Stale Data Problem

In an ordinary HTTP request-response flow, the client asks for data and the server returns a response. That completed response cannot later receive new updates. The underlying HTTP connection, however, may remain open and be reused for future requests.

For example, a stock dashboard fetches a quote at 10:00:00. If the price changes at 10:00:01, the screen still shows the old quote until it receives or requests another update. The design question is how to deliver those changes with an acceptable delay, cost, and reliability.

## 3. Comparing Communication Approaches

| Approach | How updates arrive | Direction | Typical fit | Main cost |
|---|---|---|---|---|
| Short polling | Client makes periodic HTTP requests | Request/response | Slow-changing dashboards, job status | Repeated requests and delayed freshness |
| Long polling | Server holds a request until an update or timeout; client requests again | Request/response | Infrequent updates where SSE or WebSockets are unavailable | Many held requests and repeated reconnects |
| SSE | Server streams events over a long-lived HTTP response | Server to client | Notifications, progress, live prices | Persistent streams and HTTP infrastructure configuration |
| WebSocket | Both sides exchange messages on an established connection | Bidirectional | Chat, multiplayer, collaborative editing | Connection lifecycle and cross-instance coordination |

SSE is one-way only on its event stream. The client can still send commands or mutations through separate HTTP requests. Similarly, a WebSocket can be used just for server-to-client updates, but two-way communication is often its strongest reason to choose it.

## 4. Short Polling

The client sends a request, receives an immediate response, waits, then repeats. A server may return a snapshot, a delta, or a not-modified response when appropriate.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: GET /quotes
    S-->>C: Current snapshot
    Note over C: Wait for interval
    C->>S: GET /quotes
    S-->>C: Current snapshot
```

If 100,000 clients poll every 2 seconds, the nominal rate is about 50,000 requests per second, before retries. Reusing an HTTP connection does not eliminate per-request work. Actual load depends on request timing, caching, response size, and infrastructure.

With a two-second interval, a change occurring just after a successful poll is normally discovered around the next poll, plus network and processing time. There is no strict two-second freshness guarantee: failures, slow responses, background-tab timer throttling, and retries can increase staleness.

### React example: avoid overlapping requests

This example expects an endpoint returning a JSON snapshot. It schedules the next poll after the previous request completes, aborts on unmount or URL changes, and displays errors. A production implementation should use exponential backoff with jitter, visibility-aware refresh, and possibly a data-fetching library's polling support.

```javascript
import { useEffect, useState } from 'react';

export function usePolling(url, intervalMs = 2000) {
    const [data, setData] = useState(null);
    const [error, setError] = useState(null);

    useEffect(() => {
        const controller = new AbortController();
        let timer;
        setData(null);
        setError(null);

        async function poll() {
            try {
                const response = await fetch(url, { signal: controller.signal });
                if (!response.ok) throw new Error(`HTTP ${response.status}`);
                const snapshot = await response.json();
                if (!controller.signal.aborted) {
                    setData(snapshot);
                    setError(null);
                }
            } catch (requestError) {
                if (!controller.signal.aborted) setError(requestError);
            } finally {
                if (!controller.signal.aborted) {
                    timer = setTimeout(poll, intervalMs);
                }
            }
        }

        poll();
        return () => {
            controller.abort();
            clearTimeout(timer);
        };
    }, [url, intervalMs]);

    return { data, error };
}
```

The effective interval here is response duration plus `intervalMs`, not a fixed schedule. HTTP caching and conditional requests such as `ETag`/`If-None-Match` can reduce transferred data when the API supports them; clients must handle `304 Not Modified` explicitly.

## 5. Long Polling

The client sends a request. If no update is available, the server holds it until an event arrives or a timeout expires. It then completes the response, and the client issues another request. A server may choose to batch events, but waiting a fixed time and batching everything is not required by long polling.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: GET /events?after=cursor
    Note over S: Hold until event or timeout
    S-->>C: Events and next cursor, or timeout
    C->>S: GET /events?after=nextCursor
```

Long polling can reduce empty responses for infrequent events and deliver updates sooner than a long short-poll interval. It still consumes server and proxy resources for held requests, can generate many requests when updates are frequent, and needs timeouts, retry/backoff, authorization, and cursor-based recovery. A response ends the request; an HTTP connection can still be reused.

## 6. Server-Sent Events

SSE uses a long-lived HTTP response with `Content-Type: text/event-stream`. The server sends text events as they occur. Browser `EventSource` automatically attempts to reconnect after a transient failure; call `close()` to stop it. The protocol supports event IDs and a `Last-Event-ID` on reconnect, but replay works only if the server stores and serves missed events.

```mermaid
sequenceDiagram
    participant C as Browser
    participant S as Server
    C->>S: GET /quotes/stream
    S-->>C: text/event-stream
    S-->>C: id: 101, data: quote
    S-->>C: id: 102, data: quote
    C->>S: POST /orders (separate request)
    S-->>C: Order result
```

An SSE event is UTF-8 text terminated by a blank line:

```text
id: 101
event: quote
data: {"symbol":"ABC","price":123.45}

```

### React example: consume a named event

Assume the server emits `event: quote` messages containing JSON. This deliberately demonstrates only connection and cleanup; production code must reconcile a snapshot and replay missed updates, not just keep the latest event.

```javascript
import { useEffect, useState } from 'react';

export function useQuoteStream(url) {
    const [quote, setQuote] = useState(null);
    const [connectionState, setConnectionState] = useState('connecting');

    useEffect(() => {
        setQuote(null);
        setConnectionState('connecting');
        const source = new EventSource(url);
        source.onopen = () => setConnectionState('connected');
        source.onerror = () => setConnectionState('disconnected or reconnecting');
        source.addEventListener('quote', (event) => {
            try {
                setQuote(JSON.parse(event.data));
            } catch (parseError) {
                console.error('Invalid quote event', parseError);
            }
        });
        return () => source.close();
    }, [url]);

    return { quote, connectionState };
}
```

SSE works well with one-way updates, but still requires persistent connection capacity, correct proxy buffering/timeout settings, and heartbeat comments when the infrastructure requires them. Native `EventSource` does not allow arbitrary request headers; plan authentication accordingly. Browser per-origin connection limits can matter, particularly with HTTP/1.x and multiple tabs; HTTP/2 multiplexing changes the constraint but does not make capacity unlimited.

## 7. WebSockets

A client establishes a WebSocket connection with a compatible server. In the common HTTP/1.1 handshake, the request is upgraded to WebSocket. After establishment, either side can send messages independently without waiting for an application response to each message. Connections can close because of networks, deployments, timeouts, or either peer; they are not permanent.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as WebSocket server
    C->>S: Establish connection
    S-->>C: Connection accepted
    C->>S: Join room / send message
    S-->>C: Message or update
    C->>S: Another update
    Note over C,S: Either side may close or disconnect
```

WebSockets are a good fit when both sides send frequent, low-latency messages, such as chat or collaborative editing. Message delivery, acknowledgments, ordering across reconnects, heartbeats, and recovery are application-level design concerns; opening a socket does not automatically solve them.

### Browser example: lifecycle and cleanup

```javascript
export function connectChat(url, onMessage, onStatus) {
    const socket = new WebSocket(url);

    socket.onopen = () => onStatus('connected');
    socket.onmessage = (event) => onMessage(event.data);
    socket.onerror = () => onStatus('error');
    socket.onclose = () => onStatus('disconnected');

    return {
        send(message) {
            if (socket.readyState !== WebSocket.OPEN) return false;
            socket.send(JSON.stringify(message));
            return true;
        },
        close() {
            socket.close();
        },
    };
}
```

Call `close()` from the owning component's effect cleanup. This example does not queue messages or reconnect: real applications need a defined retry policy, message IDs, acknowledgments when required, and a way to resubscribe and recover missed state. The browser WebSocket API does not provide application-level backpressure; bound queues and handle overload explicitly.

## 8. Stock Dashboard Design

### Requirements and choice

Suppose users watch a selected set of symbols, can accept a few seconds of staleness, and place relatively infrequent buy/sell orders. Start with polling if the request rate and freshness meet the budget. Choose SSE if prompt one-way updates are valuable and persistent streaming is operationally justified. Use WebSocket if the product also requires frequent client-to-server messages or other bidirectional interaction. There is no universal best transport for all stock applications.

### Example architecture using SSE

```mermaid
flowchart LR
    Market[Market data source] --> Ingest[Ingestion and quote service]
    Ingest --> Store[Snapshot and event history]
    Ingest --> Bus[Pub/sub or event bus]
    Bus --> StreamA[Streaming instance A]
    Bus --> StreamB[Streaming instance B]
    Store --> API[Snapshot and order API]
    API --> Browser[React dashboard]
    StreamA --> Browser
    Browser -->|Buy / sell request| API
```

1. The dashboard fetches an authoritative snapshot plus its version or cursor. Subscribe and reconcile using a server-supported cursor/replay contract so an update between snapshot and stream setup is not lost.
2. Subscribe only to the user's selected symbols. A shared stream can multiplex them; avoid opening a connection per row.
3. Apply versioned updates to normalized state and ignore duplicate or older events where the ordering contract permits. Batch or coalesce rapid quote updates before rendering; do not silently coalesce order events that must all be processed.
4. On disconnect, show a stale/reconnecting indicator. Resume from a retained event cursor if supported; otherwise fetch a fresh snapshot and re-establish the stream. Do not assume SSE or WebSocket automatically recovers missed events.
5. Send buy/sell orders through a separate authenticated API. Use server-side validation and idempotency keys as appropriate; display confirmed order state and handle failure. Live prices alone are not trade execution guarantees.

### Multiple server instances

Persistent connections terminate on individual instances. Publish events through a shared broker or equivalent fan-out mechanism so every relevant instance can notify its connected clients. WebSocket and SSE both need this kind of coordination when scaled across instances. Horizontal scaling is possible; it requires connection capacity planning, load balancing, reconnection, and shared event distribution, not just a bigger machine.

Short-polling requests may go to different instances, but a load balancer does not guarantee that each request picks a different server. All instances must be able to read consistent enough shared state. Polling still generates aggregate load and can fail; horizontal scaling does not make those costs disappear.

## 9. Reliability, Security, and Scaling

- **Delivery semantics:** Decide whether duplicates, loss, reordering, and eventual consistency are acceptable. Use event IDs, cursors, idempotent handlers, durable history, and acknowledgments when the product requires them.
- **Reconnect:** Use exponential backoff with jitter and cap retries. Restore subscriptions and reconcile from a cursor or a snapshot. Test server restarts, network loss, and browser sleep.
- **Flow control:** Monitor client lag, limit message and queue sizes, and batch or coalesce replaceable updates. Protect the main thread and bound client memory.
- **Security:** Authenticate the connection and authorize each subscription or room. Use HTTPS/WSS, validate and rate-limit messages, check origins for browser WebSockets, and protect cookie-authenticated mutations against CSRF. Avoid placing bearer tokens in URLs that may be logged.
- **Operations:** Track active connections, reconnect rate, dropped messages, event lag, request rate, error rates, and end-to-end update latency. Configure load balancers, proxies, and idle timeouts for the selected transport.
- **User experience:** Indicate stale data and reconnecting states; give users a retry or refresh path. Account for background-tab throttling and avoid excessive re-renders under rapid updates.

## 10. Interview Questions

**Q: Why can data become stale after an HTTP response?**  
A: A completed response is a snapshot at a point in time. Later server changes need a new request or a stream to reach the client. The underlying HTTP connection can be reused.

**Q: How do short and long polling differ?**  
A: Short polling responds immediately and waits on the client between requests. Long polling holds a request on the server until an event or timeout, then the client requests again.

**Q: SSE or WebSocket for live prices?**  
A: Either can work. If the main requirement is server-to-client updates and commands can use HTTP, SSE is a natural option. Pick WebSocket when frequent two-way messages justify it; compare operational constraints and measured latency.

**Q: Can WebSockets scale horizontally?**  
A: Yes. Multiple instances can handle connections, with a broker or shared event system for cross-instance fan-out and a reconnect/resume plan. SSE also needs connection and fan-out planning.

**Q: Does a two-second poll interval guarantee data is at most two seconds old?**  
A: No. Network latency, request failures, throttling, server processing, and retries can increase the delay. Treat the interval as part of a freshness budget, not a hard guarantee.

**Q: What happens when a client disconnects?**  
A: Show that the data may be stale, reconnect with backoff, reauthorize and restore subscriptions, then replay from a cursor or fetch a fresh snapshot. The server must support replay; a transport alone does not guarantee it.

---

## 11. Pub/Sub for Real-Time Applications

### What is pub/sub?

Publish/subscribe is a messaging pattern: a **publisher** emits an event to a topic or channel, and interested **subscribers** receive it through a messaging system. The publisher does not need to know every subscriber directly. The broker routes events according to its subscription model.

For live chat, the chat service can publish a `message.created` event for a conversation. Gateway instances subscribed to relevant events forward it to connected participants. WebSocket is the browser-to-gateway transport; pub/sub is an internal distribution pattern. They solve different problems and are often used together.

```mermaid
flowchart LR
        Sender[Sender browser] -->|WebSocket send| GatewayA[Gateway A]
        GatewayA --> Service[Chat service]
        Service --> DB[(Message database)]
        Service --> Broker[Pub/sub broker]
        Broker --> GatewayA
        Broker --> GatewayB[Gateway B]
        GatewayA -->|WebSocket event| Device1[Recipient device 1]
        GatewayB -->|WebSocket event| Device2[Recipient device 2]
```

This diagram shows the roles, not an atomic persistence/publish implementation. For a reliable durable message flow, use the transaction and outbox design in the next section.

### Topic, consumer group, and fan-out

- A **topic/channel** identifies an event stream or routing destination; choose a naming and partitioning strategy appropriate to your broker and scale.
- A **subscription** expresses interest in events. The server must authorize conversation membership; a topic name is not an authorization boundary.
- A **consumer group** in systems such as Kafka typically distributes records in a partition among group members for parallel processing. It is not automatically broadcast to every gateway. If multiple gateways need an event, design an explicit fan-out layer, independent subscriptions, or route it to gateways hosting the intended users.
- A **queue/work-sharing** pattern has workers divide work; **broadcast** delivers to all intended subscribers. Do not assume one implies the other.

### Ephemeral pub/sub versus durable event streams

| Choice | Typical behavior | Chat implication |
|---|---|---|
| Ephemeral pub/sub, such as Redis Pub/Sub | Subscribers receive events while connected; an unavailable subscriber can miss them | Useful for low-latency notification/fan-out, but recover missed chat messages from durable storage |
| Durable stream or log, such as Kafka or Redis Streams | Events can be retained and consumers can resume according to product configuration and retention | Supports replay, but still requires idempotency, ordering design, and a retention/recovery plan |

Specific broker guarantees depend on configuration and failure conditions. Broker acknowledgment is not proof that a browser received, displayed, or read a message. The database or durable log is the source of truth; an in-memory subscriber or WebSocket alone is not durable message history.

### Ordering and delivery

At-most-once can lose an event; at-least-once can deliver duplicates. Even when a broker supports exactly-once processing within a defined scope, that does not automatically provide end-to-end exactly-once display across database, broker, network, and browser. Use stable IDs and idempotent handlers instead of making an unqualified exactly-once claim.

If message order matters, define the scope, usually **per conversation**, not globally. A broker may preserve order only within one partition under its documented conditions. Route a conversation consistently and use a server-assigned sequence or ordered cursor with an explicit ordering contract. Do not assume wall-clock timestamps are a reliable total order.

## 12. Live Chat System Design

### Requirements and non-goals

Assume authenticated one-to-one and group chat, message history, reconnect and sync, multiple devices, and optional typing/presence/read receipts. Agree on latency, availability, retention, expected room size, and whether end-to-end encryption is required. This is a general design, not a claim about DCT's actual architecture.

Treat durable messages separately from ephemeral signals: lost typing events may be acceptable, but chat messages need a durable write and recovery path. Presence is usually approximate because a lost network connection may not be detected immediately.

### Message lifecycle

1. The frontend creates a unique `clientMessageId`, adds an optimistic message with status `sending`, and submits it with `conversationId` and body. Reuse the same ID for retries of the same logical send; do not generate a new ID on every retry.
2. The gateway authenticates the connection and the service authorizes the sender for that conversation. Validate message size, content, rate limits, and membership on the server.
3. In one database transaction, store the message and an outbox event. Enforce an idempotency constraint scoped to the sender and `clientMessageId`; reject conflicting reuse of the same key with a different payload. Assign a server message ID and per-conversation ordering value under the chosen ordering contract.
4. After the transaction commits, acknowledge the sender as `sent` with the canonical ID and ordering value. `sent` here means durably accepted by the service, not that the recipient saw it. If the acknowledgment is lost, the retry returns the existing result.
5. An outbox relay publishes the event to the broker and retries failures. Publication or consumption can happen more than once, so gateways and clients deduplicate using the stable message/event ID. Each relevant gateway fans out to its currently connected authorized devices.
6. On receipt, the frontend reconciles its optimistic entry using `clientMessageId` and canonical message ID. A recipient may acknowledge `delivered` according to a defined device policy; `read` is a separate, explicit user action or product rule. The server persists receipts as required.
7. After reconnect, the client reauthenticates, resubscribes, and retrieves missed history using the server's ordered cursor. Reconcile duplicates, display any still-unconfirmed sends, and retry according to the policy.

The transactional outbox avoids the dual-write failure where a message commits but publication fails, or a published event refers to a rolled-back message. The relay can publish and crash before marking an event complete, so duplicate handling is still necessary. Gateways may use ephemeral pub/sub for immediate delivery provided durable history supports recovery.

### Example event contract

```json
{
    "eventId": "evt_789",
    "type": "message.created",
    "conversationId": "conv_123",
    "messageId": "msg_456",
    "clientMessageId": "client_abc",
    "senderId": "user_42",
    "sequence": 815,
    "createdAt": "2026-12-07T10:00:00Z",
    "body": "Hello"
}
```

This is a conceptual contract. Include only fields authorized recipients need; version the schema and define edit/delete events, content limits, and retention. A production system may avoid putting message bodies into a broker depending on privacy and access requirements.

### Frontend state and recovery

- Store messages by stable ID, with ordered IDs per conversation. Track optimistic messages, canonical IDs, status, and the last **safely applied** server cursor. Keep this state separate from ephemeral typing and presence.
- Define the history API's ordering and cursor semantics. Fetch missed history and merge live events idempotently; avoid a snapshot/subscription race by using a server-supported high-water mark and replay, or subscribe first and buffer while fetching history.
- Do not advance a resume cursor past a missing event unless the server contract makes that safe. Numeric sequences are not necessarily gapless: rollback, filtering, retention, or authorization can create legitimate gaps. Use the server's cursor and reconciliation contract, not arithmetic assumptions alone.
- Display `sending`, `sent`, `delivered`, `read`, and `failed` only with agreed meanings. A socket write or broker acknowledgment is not a recipient read receipt. Provide retry for a failed send without silently losing the draft.
- Paginate older history and virtualize long message lists when needed. Preserve the viewport when older messages are prepended; show a new-message indicator instead of forcing a user reading older messages to the bottom.
- Clean up sockets and listeners on unmount or account change. Handle token expiration, multiple tabs/devices, backgrounding, mobile sleep, accessibility, and focus. Re-check authorization when joining or resuming a conversation.

### Sizing example and scaling choices

Assume 100,000 concurrent connections and an average of one sent message per user per minute: about 1,667 incoming messages/second before bursts. If every message fans out to an average of two recipient devices, that is roughly 3,334 recipient deliveries/second, excluding sender echoes, receipts, and retries. These are illustrative assumptions, not DCT measurements; peak traffic and large groups can be much higher.

Scale gateways horizontally based on measured connection, file-descriptor, memory, bandwidth, and CPU limits. Partition conversation traffic where useful, monitor hot rooms/partitions, and separate connection management from persistence. A load balancer routes each established connection to one gateway; reconnects may land elsewhere, so session recovery cannot depend only on process memory. Sticky sessions are not a substitute for shared durable state.

## 13. Scaling, Failures, and Edge-Case Questions

### Pub/sub and distributed systems

**Q: A sender and recipient are connected to different gateway servers. How does the message reach the recipient?**  
A: Persist the message, publish a durable event via the outbox, then route/fan out through the broker to gateways hosting authorized recipient sessions. Gateways deliver to their local sockets. Recover from history if a gateway misses the live event.

**Q: Why not put every gateway in one Kafka consumer group and expect each to receive every event?**  
A: Consumers in a group share partitions; a record is normally assigned to one member of that group, not broadcast to all. Design explicit fan-out or recipient-aware routing, and account for partition limits and rebalancing.

**Q: What if the database commit succeeds but the broker is down?**  
A: A transactional outbox keeps the message and pending event in the same committed transaction. The relay retries when the broker recovers. Alert on outbox backlog and lag; cap resource growth and define operational recovery.

**Q: What if the relay publishes and crashes before marking the event as published?**  
A: It can publish again. Consumers and clients must handle duplicates using stable event/message IDs; ensure side effects such as unread counts are idempotent too.

**Q: Do we have exactly-once delivery?**  
A: Do not claim it end to end just because a broker offers a feature with that name. State the actual scope and implement idempotent writes and consumers for retries and duplicates.

**Q: How do we preserve ordering in a group chat?**  
A: Specify per-conversation ordering, assign an authoritative ordering value, and consistently route the conversation through an ordering mechanism. Handle duplicates and out-of-order arrival; explain throughput tradeoffs for a very hot conversation. Cross-conversation total order is generally unnecessary.

### Failures and reconnects

**Q: The message is saved but the sender never receives an acknowledgment. What happens?**  
A: Show an unconfirmed state and retry with the same idempotency key. The server returns the existing canonical message rather than creating a duplicate. Do not mark the message failed permanently just because one acknowledgment was lost.

**Q: The recipient is offline or a gateway crashes. Are messages lost?**  
A: Live delivery may be missed, but durable history remains authoritative. Reconnect with backoff, reauthorize, restore subscriptions, and fetch from a safe cursor. Define what happens when the cursor has expired or history was deleted.

**Q: What if a client disconnects while synchronizing history?**  
A: Reconnect and repeat reconciliation from the last safely applied cursor, deduplicating by stable ID. A high-water mark or buffer plus replay must cover the boundary between the history request and the live subscription.

**Q: Events arrive twice or out of order. How should the UI behave?**  
A: Merge by message ID, apply the server's ordering/version contract, and avoid double-applying receipts or unread counts. Buffer or reconcile when required by the contract; do not blindly discard an older message that was never applied.

**Q: How do we prevent a reconnect storm after a deployment or outage?**  
A: Use exponential backoff with jitter and bounded retries on clients; spread server restarts, protect the handshake path with capacity limits, and monitor reconnect and authentication load. Restore state without all clients aggressively fetching full history at once.

**Q: What if a broker or partition is unavailable for a long time?**  
A: Preserve committed messages in durable storage and queue outbox events within defined limits. Expose degraded delivery, alert on lag, apply backpressure or reject new writes if capacity is exhausted, and recover using the documented replay and retention policy.

### Product and security edge cases

**Q: What happens if a user is removed from a conversation while connected or offline?**  
A: Enforce membership on every subscription, send, and history/replay request. Revoke active subscriptions promptly and define whether past history remains visible. Do not trust an old room subscription or a cursor as proof of authorization.

**Q: How do multiple devices affect delivery and read receipts?**  
A: Define whether `delivered` means one device or all devices, and whether read state is per user or device. Synchronize receipts across devices and make updates idempotent; avoid treating a browser connection as proof of a human reading a message.

**Q: What if a recipient is slow or a large room is very busy?**  
A: Bound gateway/client queues and apply rate limits and backpressure. Drop or coalesce replaceable signals such as typing, not durable chat messages; disconnect and resync lagging clients when appropriate. For large rooms, partition fan-out and measure hot spots.

**Q: What about edits, deletes, attachments, and abuse?**  
A: Authorize each operation, version edits, define delete/tombstone and retention behavior, and ensure history/replay reflects it. Upload attachments separately with size/type limits and malware scanning as appropriate; rate-limit and validate input, and render message content safely to prevent XSS.

**Q: How do you know the system is healthy?**  
A: Monitor connection count, send/ack latency, fan-out and end-to-end latency, broker and outbox lag, reconnects, dropped events, queue sizes, duplicate/retry rates, history-sync failures, and authorization errors. Define SLOs and test gateway, broker, and database failure with realistic load.

### Discussing your DCT experience

Use your actual implementation details; do not claim guarantees or metrics you cannot verify. A useful answer structure is:

1. **Problem and scale:** What users needed, the real-time behavior, and the actual traffic or latency targets if known.
2. **Your ownership:** What you built or debugged, your frontend and backend boundaries, and the technology actually used.
3. **Message flow:** How a message was sent, stored, distributed, displayed, and recovered after a disconnect.
4. **Tradeoffs and failures:** What happened with duplicate events, ordering, retries, or server restarts; distinguish implemented behavior from improvements you would propose.
5. **Evidence:** Relevant tests, monitoring, incidents, and measured outcomes. If a number or guarantee is unknown, say so and explain how you would verify it.