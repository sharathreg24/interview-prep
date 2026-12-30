# Day 16 — TypeScript Strict Mode

## Concept
`"strict": true` in `tsconfig.json` turns on a family of stricter checks: `strictNullChecks` (`null`/`undefined` are not assignable to other types), `noImplicitAny` (untyped parameters/values error instead of silently becoming `any`), `strictFunctionTypes` (contravariant parameter checking), `strictBindCallApply`, `strictPropertyInitialization` (class fields must be initialized or definitely assigned), `noImplicitThis`, and `alwaysStrict` (emits `"use strict"`). It is a compile-time setting only — it changes what errors you get, not runtime behavior, except for the emitted `use strict` directive.

## Example
```jsonc
// tsconfig.json
{ "compilerOptions": { "strict": true } }
```
```ts
function greet(name: string | null) {
  // return name.toUpperCase(); // Error under strictNullChecks
  return name?.toUpperCase() ?? "ANONYMOUS";
}

class User {
  id: string;
  constructor(id: string) { this.id = id; }
}
```

## Interview trap
Strict mode does not make TypeScript sound or runtime-safe: values from `JSON.parse`, `any`, type assertions (`as`), and non-null assertions (`!`) still bypass it completely. Also, enabling `strict` on an existing codebase surfaces errors in waves — the usual migration is to enable flags one at a time (start with `noImplicitAny`, then `strictNullChecks`) rather than flipping `strict` and drowning in errors. New flags added in later TypeScript versions can join the `strict` family, so upgrading can introduce new errors.

## Rule of thumb
Start every new project with `strict: true`; treat `any`, `as`, and `!` as audited escape hatches, not conveniences.
