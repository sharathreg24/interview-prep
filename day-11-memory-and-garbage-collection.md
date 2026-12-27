# Day 11: Memory and Garbage Collection

JavaScript engines (V8 in Chrome/Node) manage memory automatically. You allocate objects; the garbage collector (GC) frees them once they are unreachable from a root — globals, the current call stack, and closures still in use.

## How V8 collects

- **Mark-and-sweep:** the GC walks from roots, marks everything reachable, and frees the rest. Cycles are fine — reachability, not reference counting, decides.
- **Generational:** most objects die young, so new objects go to a small "young generation" collected often and cheaply; survivors are promoted to the "old generation," collected less often.

```js
let user = { name: "Sharath" }; // reachable via `user`
user = null;                    // now unreachable -> eligible for GC

const cache = new Map();
function remember(id, data) {
  cache.set(id, data); // reachable forever via the Map -> never collected
}
```

## Common leak patterns

1. **Unbounded caches / global arrays** that only grow.
2. **Forgotten timers and listeners** — `setInterval` or `addEventListener` closures keep captured data alive.
3. **Detached DOM nodes** still referenced from JS after removal from the page.
4. **Closures** capturing large objects longer than needed.

```js
// Leak: listener + captured data live as long as the element does
function attach(el, bigData) {
  const onClick = () => console.log(bigData.length);
  el.addEventListener("click", onClick);
  return () => el.removeEventListener("click", onClick); // cleanup matters
}

// WeakMap: keys are weakly held, so entries vanish when the key is GC'd
const meta = new WeakMap();
meta.set(someObject, { seen: true }); // no leak if someObject goes away
```

## Rule of thumb

If something long-lived (a global, a timer, a listener, a cache) references it, it lives as long as that thing does. Bound your caches, clear timers, remove listeners, and reach for `WeakMap`/`WeakRef` when metadata should not keep an object alive.
