# Day 18 — Browser Rendering: Reflow & Repaint

## Concept
The rendering pipeline turns HTML/CSS into pixels: parse HTML into the DOM, parse CSS into the CSSOM, combine them into the render tree, run layout (reflow) to compute each element's geometry, paint (repaint) to draw text, colors, borders, and shadows into layers, then composite those layers on screen. Reflow is triggered by anything that changes geometry — width, height, font size, adding/removing nodes, window resize. Repaint is triggered by visual-only changes like `color`, `background`, or `visibility`. Changes to `transform` and `opacity` can skip both and go straight to compositing, which is why they are the cheapest properties to animate.

## Example
```js
// Layout thrashing: reading geometry after writing forces synchronous reflow each iteration
for (const el of items) {
  el.style.width = el.offsetWidth + 10 + "px"; // write, then read -> forced reflow
}

// Batch reads first, then writes
const widths = items.map((el) => el.offsetWidth);
items.forEach((el, i) => { el.style.width = widths[i] + 10 + "px"; });
```

## Interview trap
Reading layout properties (`offsetHeight`, `getBoundingClientRect()`, `scrollTop`, `getComputedStyle()`) after a DOM write forces the browser to flush pending style/layout synchronously — doing this in a loop is layout thrashing, even though each line looks innocent. Also, `display: none` removes an element from layout entirely (reflow on toggle), while `visibility: hidden` keeps its space and only repaints. Animating `top`/`left`/`width` reflows every frame; animating `transform: translate()` does not.

## Rule of thumb
Batch DOM reads before writes, animate `transform` and `opacity`, and reserve geometry changes for when layout genuinely needs to change.
