# Day 15 — TypeScript Narrowing & Type Guards

## Concept
Narrowing is how TypeScript refines a broad type (often a union or `unknown`) to a more specific type inside a code branch, based on runtime checks it can analyze. Built-in guards include `typeof` (for primitives), `instanceof` (for classes), the `in` operator (for property presence), equality checks, and discriminated-union tags. A custom type guard is a function whose return type is a type predicate, `value is T`, which tells the compiler: if this returns `true`, treat the value as `T`.

## Example
```ts
type ApiResult =
  | { status: "ok"; data: string[] }
  | { status: "error"; message: string };

function isOk(r: ApiResult): r is Extract<ApiResult, { status: "ok" }> {
  return r.status === "ok";
}

function handle(input: unknown) {
  if (typeof input === "string") return input.toUpperCase();
  if (input instanceof Date) return input.toISOString();
  return "unsupported";
}
```

## Interview trap
A type predicate is a promise you make to the compiler — TypeScript does not verify the guard's body actually proves `T`. A lying guard (`value is string` that returns `true` for numbers) silently defeats type safety everywhere it is used. Also, `typeof null === "object"`, so `typeof x === "object"` alone does not narrow away `null`; and narrowing can be lost inside callbacks when a mutable `let` is captured by a closure.

## Rule of thumb
Prefer built-in narrowing and discriminated unions first; write a custom guard only at trust boundaries (API responses, `JSON.parse`, `unknown`), and keep its runtime check exactly as strong as the predicate claims.
