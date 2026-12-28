# Day 12: TypeScript Generics

Generics let a function, class, or type work over many types while keeping the relationship between input and output types. Without them you would fall back to `any` and lose type safety, or duplicate the same code per type.

## Basics: type parameter and inference

```ts
function first<T>(items: T[]): T | undefined {
  return items[0];
}

const n = first([1, 2, 3]);        // T inferred as number -> n: number | undefined
const s = first(["a", "b"]);       // T inferred as string -> s: string | undefined
```

Callers usually do not write the type argument; TypeScript infers `T` from the arguments. You can pass it explicitly (`first<number>([1, 2])`) when inference has nothing to work from.

## Constraints with extends

A bare `T` promises nothing, so you cannot access properties on it. Constrain it to what you actually need:

```ts
function longest<T extends { length: number }>(a: T, b: T): T {
  return a.length >= b.length ? a : b;
}

longest("hello", "hi");   // ok, strings have length
longest([1, 2], [3]);     // ok, arrays have length
longest(10, 20);          // error: number has no length
```

## keyof: type-safe property access

```ts
function getProp<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { name: "Sharath", years: 9 };
const name = getProp(user, "name");   // string
const years = getProp(user, "years"); // number
getProp(user, "email");               // error: "email" is not a key of user
```

`K extends keyof T` restricts the key to real keys, and `T[K]` gives the exact value type for that key — this is the pattern behind type-safe form/config helpers.

## Generic types for reusable shapes

```ts
interface ApiResponse<T> {
  data: T;
  status: number;
}

type UserResponse = ApiResponse<{ id: number; name: string }>;
type ListResponse = ApiResponse<string[]>;
```

One shape, many payloads — common for API wrappers, caches (`Map<K, V>`), and React props/state.

## Rule of thumb

Use a generic when a type appears in at least two places and those places must agree (input and output, key and value). If `T` appears only once, you probably do not need a generic — a plain type or union is clearer. Constrain `T` with `extends` to the minimum you rely on, and let inference do the work at call sites.
