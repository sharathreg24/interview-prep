# Day 10: ES Modules vs CommonJS

## The concept
JavaScript has two module systems. CommonJS (`require`/`module.exports`) is Node's original system: synchronous, dynamic, evaluated at runtime. ES Modules (`import`/`export`) are the language standard used by browsers and modern Node: static structure, analyzed before execution, which enables tree-shaking.

## Code

```js
// CommonJS — dynamic, can be conditional, copies values at require time
const { readFile } = require('node:fs');
if (process.env.NODE_ENV === 'production') {
  const extra = require('./prod-only'); // allowed: require is just a function call
}
module.exports = { readFile };
```

```js
// ESM — static, hoisted, live bindings
import { readFile } from 'node:fs'; // must be top-level, known before running

export let count = 0;
export function increment() { count++; }
// Importers see the updated `count` — ESM exports are live bindings,
// not snapshots. In CommonJS, destructuring copies the value once.
```

Key differences:
- **Loading:** CJS loads synchronously; ESM loading is async (top-level `await` is allowed in ESM).
- **Analysis:** ESM imports/exports are static, so bundlers can tree-shake unused exports; CJS is dynamic, so they usually cannot.
- **Interop:** ESM can `import` CJS (default export = `module.exports`). CJS cannot `require()` ESM in older Node; newer Node supports `require(esm)` for graphs without top-level await — check your Node version before relying on it.
- **Node switch:** `.mjs` = ESM, `.cjs` = CJS, `.js` follows `"type"` in package.json (`"module"` for ESM, absent/`"commonjs"` otherwise).
- **`__dirname` / `__filename`** exist in CJS only; in ESM use `import.meta.url` with `fileURLToPath`.

## Rule of thumb
Write new code as ESM, publish libraries with both entry points if consumers still `require()`, and when an import mysteriously returns `undefined`, suspect a circular dependency — ESM live bindings and CJS partial exports both surface cycles as half-initialized modules.
