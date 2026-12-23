# Day 5 — The Event Loop

## Concept
- JavaScript runs one thing at a time on the **call stack**. Synchronous code runs to completion before any queued callback.
- **Microtasks** — `Promise` callbacks (`.then` / `.catch` / `.finally`), `queueMicrotask()`, and `await` continuations. The microtask queue is drained completely after the current task (and after the initial script) before the next task runs.
- **Macrotasks (tasks)** — `setTimeout`, `setInterval`, I/O, and UI events. The event loop takes one task per turn, then drains microtasks again.
- Rendering usually happens between tasks, after microtasks — it is not guaranteed on every turn.
- `setTimeout(fn, 0)` means "run no sooner than ~0ms, after the current stack and microtasks" — never immediately. Nested timers can be clamped to a minimum delay.

## Code
```js
console.log("1: sync");

setTimeout(() => console.log("4: timeout (macrotask)"), 0);

Promise.resolve().then(() => console.log("3: promise (microtask)"));

console.log("2: sync");

// Output: 1: sync, 2: sync, 3: promise (microtask), 4: timeout (macrotask)
```

```js
async function demo() {
  console.log("A");
  await null; // everything after await resumes as a microtask
  console.log("C");
}

demo();
console.log("B");
// Output: A, B, C
```

## Rule to remember
Order is always: **sync code → all microtasks → next macrotask → all microtasks → ...**

Interview trap: microtasks added while draining the microtask queue run in the same drain. An endless chain of microtasks starves timers and rendering, so the page never gets a chance to paint.
