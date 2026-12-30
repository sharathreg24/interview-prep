# Day 17 — TypeScript Declaration Merging

## Concept
Declaration merging is TypeScript combining multiple declarations with the same name into one. Interfaces merge: declaring `interface User` twice produces a single `User` with the members of both. Namespaces merge with each other and can merge with classes, functions, and enums to add static-like members. This is the mechanism behind augmenting library types — for example adding custom properties to Express's `Request` or to the global `Window` — via `declare global` or module augmentation (`declare module "express" { ... }`).

## Example
```ts
interface User { id: string }
interface User { name: string }
const u: User = { id: "1", name: "Sharath" }; // both members required

// Module augmentation: extend a library type
declare global {
  interface Window { analyticsId: string }
}
window.analyticsId = "UA-123"; // now type-checks
```

## Interview trap
Only interfaces (and namespaces) merge — `type` aliases do not: redeclaring `type User = ...` is a duplicate-identifier error. Merged interface members must be compatible; the same property declared with different types errors, and identical function signatures become overloads where later declarations take precedence in overload resolution. Augmentation also only works if the file is a module (has imports/exports) for `declare global`, and it changes types only — it creates nothing at runtime, so the property must actually exist.

## Rule of thumb
Use interfaces when you intend a type to be extendable or augmented by consumers; use `type` for unions, tuples, and closed shapes that should never merge.
