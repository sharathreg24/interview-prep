# Day 4 — Closures

## Concept

A **closure** is a function bundled with references to the variables in its surrounding (lexical) scope. The inner function keeps those variables alive even after the outer function has returned, so it can read and update them later.

- **Lexical scope:** a function can access variables from where it was *defined*, not where it is called.
- **Private state:** each call to the outer function creates a fresh set of variables, giving each returned function its own independent, encapsulated state — no class needed.
- **Captures variables, not values:** the closure sees later mutations of the captured variable, which is both the power and the classic pitfall.

## Code

```js
function makeCounter(start = 0) {
  let count = start; // private — only reachable through the closure
  return {
    increment() { return ++count; },
    decrement() { return --count; },
    value() { return count; },
  };
}

const a = makeCounter();
const b = makeCounter(10);

a.increment(); // 1
a.increment(); // 2
b.increment(); // 11 — independent state
console.log(a.value(), b.value()); // 2 11
// console.log(count); // ReferenceError — count is not in scope here
```

### The classic loop trap

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// logs 3, 3, 3 — var is function-scoped, so all closures share one i

for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log(j), 0);
}
// logs 0, 1, 2 — let creates a fresh binding per iteration
```

## Rule to remember

> A closure remembers the variables from where it was defined — not copies of their values. Each outer call creates fresh private state, and `let` in a loop gives each iteration its own binding to capture.
