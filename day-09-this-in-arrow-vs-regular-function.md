# Day 9 — `this` in Arrow vs Regular Functions

## The difference

- A **regular function** gets its own `this`, decided at **call time** by how it is invoked: `obj.method()` makes `this === obj`, a plain `fn()` call makes it `undefined` in strict mode (or the global object otherwise), and `call` / `apply` / `bind` can set it explicitly.
- An **arrow function** has no `this` of its own. It captures `this` **lexically** — from the surrounding scope where it was defined — and that value never changes. `call`, `apply`, and `bind` cannot rebind it, and arrow functions cannot be used as constructors (`new` throws).

## Example

```js
const user = {
  name: 'Sharath',
  greetRegular() {
    console.log('regular:', this.name);
  },
  greetArrow: () => {
    console.log('arrow:', this.name);
  },
};

user.greetRegular(); // regular: Sharath — `this` is `user`, the caller
user.greetArrow();   // arrow: undefined — `this` is the outer scope, not `user`

const detached = user.greetRegular;
detached(); // regular: undefined (strict mode) — no caller object anymore
```

The classic use case is a callback inside a method, where the arrow keeps the method's `this`:

```js
const counter = {
  count: 0,
  start() {
    setInterval(() => {
      this.count++; // arrow captures `this` from start(), so this === counter
      console.log(this.count);
    }, 1000);
  },
};

counter.start(); // 1, 2, 3, ...
```

With a regular function inside `setInterval`, `this` would no longer be `counter` (it would be `undefined` in strict mode / modules, or the timer/global object), and `this.count++` would fail or update the wrong object.

## When to use which

- Use a **regular function** for object methods, class prototype methods, and anywhere `this` should depend on the caller — including constructors and functions you plan to `bind`.
- Use an **arrow function** for callbacks and short inline functions where you want to keep the enclosing `this` (event handlers inside a class, `map` / `filter` callbacks, timers).

## Interview one-liner

"Regular functions get `this` from how they are called; arrow functions inherit `this` from where they are written and can never be rebound."
