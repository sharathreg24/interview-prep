# Day 8 — Promise.all vs Promise.allSettled

## The difference

- `Promise.all(promises)` resolves only if **every** promise resolves. It rejects as soon as the **first** promise rejects (fail-fast), and the other results are lost to the caller.
- `Promise.allSettled(promises)` never rejects because of an input promise. It waits for **all** of them to finish and returns one result object per input, in input order:
  - `{ status: 'fulfilled', value }`
  - `{ status: 'rejected', reason }`

Both preserve input order in the result array, regardless of which promise finishes first.

## Example

```js
const ok = Promise.resolve('user loaded');
const bad = Promise.reject(new Error('request failed'));

// Promise.all — one failure rejects everything
try {
  const results = await Promise.all([ok, bad]);
  console.log(results); // never runs
} catch (err) {
  console.log('all rejected:', err.message); // "request failed"
}

// Promise.allSettled — every outcome is reported
const settled = await Promise.allSettled([ok, bad]);
console.log(settled);
// [
//   { status: 'fulfilled', value: 'user loaded' },
//   { status: 'rejected', reason: Error: request failed }
// ]

const values = settled
  .filter((r) => r.status === 'fulfilled')
  .map((r) => r.value);
console.log(values); // ['user loaded']
```

## When to use which

- Use **`Promise.all`** when the results only make sense together and any failure should abort the whole operation — e.g. loading a user and their permissions before rendering a page. Failing fast also saves waiting on results you will throw away.
- Use **`Promise.allSettled`** when each task is independent and partial success is useful — e.g. uploading several files, sending notifications, or fetching widgets where one failure should not blank the rest. You then handle successes and failures separately.

## Interview one-liner

"`Promise.all` is all-or-nothing and rejects on the first failure; `Promise.allSettled` waits for everything and tells me, per promise, whether it fulfilled or rejected — so I pick based on whether partial success is acceptable."
