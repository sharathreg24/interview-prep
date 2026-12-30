# Day 14: TypeScript Discriminated Unions

## Concept

A discriminated union is a union of object types that share one property
with literal types, called the discriminant (or tag). Checking that property
narrows the union, so TypeScript knows exactly which variant you have and
which fields are safe to access.

It models "one of several shapes" precisely, instead of one loose object
with every field optional — the classic way invalid states sneak in.

## Example: API request state

```ts
type RequestState =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: string[] }
  | { status: "error"; error: Error };

function render(state: RequestState): string {
  switch (state.status) {
    case "idle":
      return "Not started";
    case "loading":
      return "Loading...";
    case "success":
      return `Loaded ${state.data.length} items`; // data exists here
    case "error":
      return `Failed: ${state.error.message}`; // error exists here
  }
}
```

`{ status: "success" }` without `data` is a compile error, and so is
reading `state.data` before narrowing. The invalid combinations simply
cannot be represented.

## Exhaustiveness check

Add a `never` check in the `default` branch so adding a new variant breaks
the build until every handler is updated:

```ts
function assertNever(value: never): never {
  throw new Error(`Unhandled case: ${JSON.stringify(value)}`);
}

// default: return assertNever(state);
```

## Interview trap / follow-up

"Why not just optional fields?" Because `{ status: "error"; data?: string[] }`
permits nonsense like an error state carrying data, and forces non-null
checks everywhere. A discriminated union pushes the proof into the type.

Also note the discriminant must be a literal type (`"success"`), not `string` —
widening it destroys narrowing. Use `as const` when building variants
from plain objects.

## Rule of thumb

If a value can be in mutually exclusive states, give each state its own
type with a shared literal tag, and let the compiler enforce handling
all of them.
