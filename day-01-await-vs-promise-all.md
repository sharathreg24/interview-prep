# Day 1: Sequential await vs Promise.all
## Sequential
await in a loop runs one at a time. Use when each step depends on the previous result, or to avoid overwhelming an API.
```js
for (const id of ids) { const user = await fetchUser(id); results.push(user); }
```
## Parallel
Promise.all starts all promises together and waits for all. Use for independent calls. Fails fast on first rejection.
```js
const results = await Promise.all(ids.map(fetchUser));
```
## Rule of thumb
Dependent or rate-limited: sequential. Independent: Promise.all. Partial failures OK: Promise.allSettled.
