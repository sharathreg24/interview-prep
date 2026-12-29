# Day 13: TypeScript Utility Types

Utility types derive a new type from an existing one, so a shape is defined once and reused instead of being copy-pasted and drifting out of sync.

## The ones interviews actually ask about

```ts
interface User {
  id: string;
  name: string;
  email: string;
  role: "admin" | "member";
}

// Partial<T>: every property optional — classic for PATCH/update payloads
type UserPatch = Partial<User>;

// Required<T>: the opposite — every property mandatory
type CompleteUser = Required<User>;

// Pick<T, K>: keep only the listed keys — e.g. a public profile view
type PublicUser = Pick<User, "id" | "name">;

// Omit<T, K>: drop the listed keys — e.g. form input before the server assigns an id
type NewUserInput = Omit<User, "id">;

// Record<K, V>: an object type with known keys and a uniform value type
type RolePermissions = Record<User["role"], string[]>;

// Readonly<T>: properties cannot be reassigned (shallow only)
type FrozenUser = Readonly<User>;
```

Two more that come up with functions:

```ts
function createUser(input: NewUserInput) {
  return { ...input, id: crypto.randomUUID() };
}

type CreateUserResult = ReturnType<typeof createUser>; // inferred, never hand-written
type CreateUserArgs = Parameters<typeof createUser>;     // [input: NewUserInput]
```

## Why it matters

- **Single source of truth:** change `User` once and `UserPatch`, `PublicUser`, and `NewUserInput` all follow. Hand-written duplicates silently diverge.
- **Intent in the type:** `Omit<User, "id">` tells the next reader "everything except the server-generated id" better than a fresh interface with the same fields.
- **Safer refactors:** renaming a property in `User` breaks the derived types at compile time, exactly where you want the error.

## Traps

- `Partial` and `Readonly` are **shallow** — nested objects keep their original modifiers. Deep versions need a mapped type you write yourself.
- `Omit` does not check that the keys you omit actually exist on `T` (it is built on `Pick` + `Exclude`), so a typo'd key fails silently. `Pick` does check its keys.
- `Record<string, V>` throws away key safety; prefer a union of known keys when you have one.

## Rule of thumb

Define the canonical shape once, then derive every variant with `Partial`, `Pick`, `Omit`, `Record`, and `Readonly` instead of re-declaring near-identical interfaces — if two types must change together, one should be derived from the other.
