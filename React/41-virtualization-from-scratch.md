# Virtualization From Scratch: Large Lists in React

## Table of Contents
1. The Problem
2. The Mental Model
3. Scroll Geometry
4. Solution One: Position Each Row
5. Solution Two: Move a Sliding Window
6. Overscan and Smooth Scrolling
7. Rendering One Million Records
8. Tradeoffs and When Not to Virtualize
9. Interview Questions

---

## 1. The Problem

Rendering every record in a list creates a DOM node for every row, even though only a small portion of the list is visible. A list of 10,000 rows might show 15 rows in a viewport, while the browser still has to manage all 10,000 row subtrees.

Try a deliberately naive list to observe the difference as `items.length` grows:

```jsx
function NaiveList({ items }) {
    return (
        <div className="listViewport">
            {items.map((item) => (
                <div className="row" key={item.id}>
                    {item.label}
                </div>
            ))}
        </div>
    );
}
```

The exact point where scrolling becomes slow depends on the device, browser, row complexity, styles, images, and event handlers. There is no universal safe DOM-node limit. Measure the actual page with browser performance tools instead of relying on a fixed number.

Virtualization, also called windowing, keeps only the rows near the viewport mounted. It does **not** make a million records free to fetch, store, filter, or sort. It bounds the rendered DOM; data loading and processing need their own strategy.

## 2. The Mental Model

A virtual list has three pieces:

1. A fixed-size scroll viewport.
2. A spacer whose height represents the full list, so the scrollbar has the right range.
3. A small rendered window of rows positioned where their full-list rows belong.

As the user scrolls, calculate which row indexes intersect the viewport, render that slice plus a small buffer, and update the window. The mounted row count stays close to the visible row count instead of growing with the total data count.

This walkthrough assumes fixed-height rows. Variable-height rows need measurement and a more advanced index-to-offset strategy; use a well-maintained virtualization library for that complexity.

## 3. Scroll Geometry

For a scrollable element:

- `scrollTop` is how many CSS pixels have been scrolled from the top.
- `clientHeight` is the visible inner height of the scroll viewport.
- `scrollHeight` is the total scrollable content height, including content outside the viewport.

With a fixed row height `rowHeight`:

```text
firstVisibleIndex = floor(scrollTop / rowHeight)
visibleRowCount   = ceil(clientHeight / rowHeight)
lastVisibleIndex  = firstVisibleIndex + visibleRowCount
```

Clamp indexes to the data bounds. Add overscan afterward so a few rows above and below the visible range are already mounted.

## 4. Solution One: Position Each Row

This version gives each rendered row an absolute `top` based on its real index. The spacer provides the full scroll height; the rows occupy only the current window.

```jsx
import { useState } from 'react';

const ROW_HEIGHT = 36;
const VIEWPORT_HEIGHT = 360;
const OVERSCAN = 4;

export function VirtualList({ items, renderRow }) {
    const [scrollTop, setScrollTop] = useState(0);

    const firstVisibleIndex = Math.floor(scrollTop / ROW_HEIGHT);
    const startIndex = Math.max(0, firstVisibleIndex - OVERSCAN);
    const visibleRowCount = Math.ceil(VIEWPORT_HEIGHT / ROW_HEIGHT);
    const endIndex = Math.min(
        items.length,
        firstVisibleIndex + visibleRowCount + OVERSCAN
    );

    const renderedItems = items.slice(startIndex, endIndex);

    return (
        <div
            role="list"
            aria-label="Virtualized results"
            onScroll={(event) => setScrollTop(event.currentTarget.scrollTop)}
            style={{
                height: VIEWPORT_HEIGHT,
                overflowY: 'auto',
                position: 'relative',
            }}
        >
            <div style={{ height: items.length * ROW_HEIGHT }}>
                {renderedItems.map((item, offset) => {
                    const index = startIndex + offset;

                    return (
                        <div
                            role="listitem"
                            key={item.id}
                            aria-posinset={index + 1}
                            aria-setsize={items.length}
                            style={{
                                height: ROW_HEIGHT,
                                position: 'absolute',
                                top: index * ROW_HEIGHT,
                                left: 0,
                                right: 0,
                            }}
                        >
                            {renderRow(item, index)}
                        </div>
                    );
                })}
            </div>
        </div>
    );
}
```

The consumer owns the row content and can pass any JSX through `renderRow`:

```jsx
<VirtualList
    items={users}
    renderRow={(user, index) => (
        <UserRow user={user} rank={index + 1} />
    )}
/>
```

This render-prop API is sometimes named `rowRenderer`, `renderItem`, or expressed as a function-valued `children` prop. The important part is that the list controls the window while the caller controls each row's content.

### Keep the viewport height configurable

The example uses constants to make the geometry visible. A reusable component should accept its viewport and row dimensions as props (or measure a responsive viewport), and ensure the CSS row height matches the `rowHeight` used in the calculations. If they differ, rows drift and the scroll range becomes inaccurate.

## 5. Solution Two: Move a Sliding Window

Instead of assigning each row a `top`, render the current slice inside one absolutely positioned window and translate that window by the first rendered row's offset:

```jsx
const windowStyle = {
    position: 'absolute',
    top: 0,
    left: 0,
    right: 0,
    transform: `translateY(${startIndex * ROW_HEIGHT}px)`,
};
```

The spacer remains `items.length * ROW_HEIGHT` pixels tall. The translated window contains only the slice from `startIndex` to `endIndex`, and each row is in normal flow at a fixed height. This avoids changing the `top` style on every row; the tradeoff is that the window itself moves as the range changes. Profile both approaches in the target UI rather than assuming one is always faster.

## 6. Overscan and Smooth Scrolling

If the rendered window contains only rows currently visible, a fast scroll can move the viewport ahead of the next render and briefly reveal an empty area. Overscan renders a few extra rows on each side:

```text
startIndex = max(0, firstVisibleIndex - overscan)
endIndex   = min(items.length, lastVisibleIndex + overscan)
```

More overscan reduces blank flashes but mounts more rows. Keep it modest and tune it against actual scroll speed and row cost. Very expensive row components can still lag even with virtualization; profile them and reduce unnecessary work.

## 7. Rendering One Million Records

Virtualization can keep the number of mounted row elements roughly constant while the logical list is very large. However, this code still receives the complete `items` array. For production-scale data, combine techniques according to the product:

- Fetch data in pages or cursor-based batches instead of downloading everything at once.
- Virtualize the loaded rows so the DOM remains bounded.
- Keep filtering and sorting on the server when they would require expensive work over a huge client-side collection.
- Avoid constructing large derived arrays on every scroll; only calculate the visible range and slice needed for the current render.
- For datasets larger than the browser's reliable scrollable element dimensions, use segmented or paged scrolling rather than one enormous spacer. Browser limits vary.
- Prefer a maintained library such as `@tanstack/react-virtual` or `react-window` when the UI needs dynamic measurements, grids, sticky regions, scroll restoration, or robust accessibility behavior.

The right interview answer is not “virtualization lets the browser load a million rows.” It is: “Virtualization bounds mounted UI elements; I would separately control how much data reaches the client and how it is processed.”

## 8. Tradeoffs and When Not to Virtualize

Virtualization is not free:

- Off-screen rows are not mounted, so browser Find-in-page and selecting text across the full list may not work as users expect.
- Screen-reader position and collection-size information need careful semantics; test with the assistive technologies the product supports.
- Keyboard focus can be lost when a focused row unmounts. Focus management and keeping the active row rendered need deliberate handling.
- Variable-height rows, sticky headers, grids, and scroll restoration need more involved measurement and positioning logic.
- A huge spacer can run into browser-specific scroll-size limits.
- Too little overscan can flash blank space; too much reduces the DOM savings.

Choose the simplest technique that solves the observed bottleneck:

| Technique | Useful when | Important limitation |
|---|---|---|
| Pagination | Search results, tables, admin screens, direct page navigation | Adds page changes and breaks continuous browsing |
| Infinite loading | Feeds where users browse progressively | The DOM keeps growing unless old rows are removed or virtualized |
| `content-visibility: auto` | Long mostly-static documents and sections | Content remains in the DOM; it is not a substitute for virtualization on massive interactive lists |
| Virtualization | Large interactive lists where continuous scrolling matters | Adds complexity around focus, accessibility, measurement, and browser scroll limits |

## 9. Interview Questions

### What problem does list virtualization solve?

It reduces the number of mounted DOM rows by rendering only the viewport range and a small overscan buffer. It improves rendering and scrolling for large lists but does not reduce the cost of downloading or processing all data by itself.

### How do `scrollTop`, `clientHeight`, and `scrollHeight` differ?

`scrollTop` is the current vertical offset, `clientHeight` is the visible viewport height, and `scrollHeight` is the full content height, including the part outside the viewport.

### How do you find the first row for fixed-height items?

Use `Math.floor(scrollTop / rowHeight)`, then clamp the result and expand the rendered range by the viewport's visible row count and overscan.

### How would you render one million records?

First establish whether the client needs all records. Use server-side pagination or cursor loading where appropriate, then virtualize loaded rows to keep DOM size bounded. If the logical scroll range exceeds browser limits, segment the range or use pages rather than a single giant spacer.

### When would you avoid virtualization?

For small lists, where virtualization complexity is not justified; for long static pages where `content-visibility` is enough; or where full-document search, selection, and simple accessibility semantics are core requirements and the list is not large enough to cause a measured performance problem.