# Day 22: Service Workers

A service worker is a script the browser runs in the background, separate from the page, that can intercept network requests for its scope. It is the engine behind PWAs: offline support, caching strategies, and push notifications. It has no DOM access, runs on its own thread, and only works over HTTPS (or localhost).

## Lifecycle

1. **Register** — page calls `navigator.serviceWorker.register('/sw.js')`.
2. **Install** — worker downloads; precache static assets here. It then enters the *waiting* state if an older worker still controls open pages.
3. **Activate** — old caches are cleaned up; the new worker takes control.
4. **Fetch** — every request in scope fires a `fetch` event the worker can answer from cache, network, or both.

A new version does not take over immediately by default. `self.skipWaiting()` in install and `clients.claim()` in activate force the handover — useful, but risky if the new worker expects new asset versions while old pages are still open.

## Caching strategies

```js
// Cache-first: static assets (hashed JS/CSS, fonts, images)
self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request).then((hit) => hit || fetch(event.request))
  );
});

// Network-first: HTML / API data that should be fresh, cache as offline fallback
self.addEventListener('fetch', (event) => {
  event.respondWith(
    fetch(event.request)
      .then((res) => {
        const copy = res.clone();
        caches.open('v1').then((c) => c.put(event.request, copy));
        return res;
      })
      .catch(() => caches.match(event.request))
  );
});
```

- **Cache-first** — fast, but stale until the cache name/version changes.
- **Network-first** — fresh when online, resilient offline; slower on flaky networks.
- **Stale-while-revalidate** — serve cache instantly, update in the background; good for avatars, non-critical data.

## Gotchas interviewers probe

- Scope is limited to the path the worker file is served from — `/js/sw.js` cannot control `/`.
- Version your caches (`static-v3`) and delete old ones on activate, or users keep stale bundles forever.
- Never cache authenticated/personalized API responses in a shared cache key without thinking — cache storage is per-origin, not per-user.
- DevTools "Update on reload" / "Bypass for network" exist because stale workers make debugging confusing.

## Rule of thumb

Static, hashed assets: cache-first. HTML and data: network-first or stale-while-revalidate. Always version caches and plan the update path — a service worker you cannot update is a bug you ship to every returning user.
