# Day 7: Equality, Coercion, and typeof Traps

## The core idea

`===` (strict equality) compares type and value with no conversion.
`==` (loose equality) converts operands to a common type first, using rules
that are hard to predict at a glance. Most interview traps come from that
hidden conversion.

## Code

```js
// Strict: no conversion
1 === "1";        // false — different types
null === undefined; // false

// Loose: conversion happens first
1 == "1";         // true  — "1" converts to 1
0 == false;       // true  — false converts to 0
"" == false;      // true  — both convert to 0
null == undefined; // true — special case, only equal to each other
null == 0;        // false — null converts to nothing here

// The classic trap
[] == ![];        // true
// ![] is false, then [] == false -> "" == 0 -> 0 == 0
[] === ![];       // false — no conversion under ===

// NaN is not equal to anything, including itself
NaN === NaN;          // false
Number.isNaN(NaN);    // true — use this, not global isNaN
isNaN("hello");       // true — global isNaN coerces first
Number.isNaN("hello"); // false — no coercion

// Floating point
0.1 + 0.2 === 0.3;                    // false (0.30000000000000004)
Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON; // true

// typeof traps
typeof null;      // "object" — historic bug from 1995, kept for compatibility
typeof undefined; // "undefined"
typeof NaN;       // "number"
typeof [];        // "object" — use Array.isArray([]) instead
typeof (() => {}); // "function"
```

## Why it matters in real code

- Comparing API values: `"0"` from a query string vs `0` from JSON behaves
  differently under `==` and `===`. Convert explicitly at the boundary:
  `Number(value) === 0`.
- Money: never compare floats for equality. Use integer cents, or an
  epsilon check for measurements.
- Checking for missing values: `x == null` is the one idiomatic use of
  `==` — it is true for both `null` and `undefined`, and nothing else.

## Rule of thumb

Default to `===` and convert types explicitly where data enters your code.
The only `==` worth writing on purpose is `x == null`. If a comparison
needs a conversion table to explain, rewrite it.
