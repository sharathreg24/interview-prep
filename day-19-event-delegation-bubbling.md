# Day 19 — Event Delegation & Bubbling

## Concept
Most DOM events travel in three phases: capturing (window down to the target's parent), target, and bubbling (target back up to window). Event delegation exploits bubbling: instead of attaching a listener to every child, attach one listener to a common ancestor and use `event.target` (often with `closest()`) to work out which child was actually interacted with. This uses less memory, and it automatically handles children added later — no rebinding needed.

## Example
```js
// One listener handles current and future list items
list.addEventListener("click", (event) => {
  const item = event.target.closest("li[data-id]");
  if (!item || !list.contains(item)) return;
  console.log("clicked", item.dataset.id);
});

// event.target = deepest element clicked
// event.currentTarget = element the listener is attached to (the list)
```

## Interview trap
Not all events bubble: `focus`, `blur`, `mouseenter`, `mouseleave`, `load`, and `scroll` (on elements) do not — use their bubbling counterparts `focusin`/`focusout` or capture phase for delegation. `event.target` is often a nested child (a span inside the button), so checking `event.target.tagName` directly fails; `closest()` is the fix. And `stopPropagation()` in a child handler silently breaks delegation on ancestors, while `stopImmediatePropagation()` also blocks other listeners on the same element.

## Rule of thumb
Delegate on the nearest stable ancestor, resolve the real target with `closest()`, and reach for `stopPropagation()` only when you truly mean to cut off ancestors.
