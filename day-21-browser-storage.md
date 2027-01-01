# Day 21: Browser Storage — localStorage vs sessionStorage vs Cookies vs IndexedDB

## The concept

All four store data in the browser, but they differ in lifetime, size, whether
they are sent to the server, and whether access is synchronous.

| | localStorage | sessionStorage | Cookies | IndexedDB |
|---|---|---|---|---|
| Lifetime | Until cleared | Tab/session ends | Expiry you set | Until cleared |
| Size | ~5 MB / origin | ~5 MB / origin | ~4 KB each | Large (quota-based) |
| Sent to server | No | No | Yes, every matching request | No |
| API | Sync, strings only | Sync, strings only | `document.cookie` string | Async, structured data |
| Scope | Origin, all tabs | Origin + tab | Domain + path | Origin |

Key traps:

- **localStorage is synchronous** — large reads/writes block the main thread.
- **Strings only** — objects need `JSON.stringify` / `JSON.parse`, and parse
  can throw on corrupted data.
- **XSS exposure** — anything in localStorage/sessionStorage is readable by
  any script on the origin, so never store auth tokens there if you can use
  an `HttpOnly` cookie instead (HttpOnly cookies are not readable from JS).
- **Cookies ride along** — because they are sent on every request, keep them
  small; set `Secure`, `SameSite`, and `HttpOnly` where appropriate.
- **sessionStorage is per-tab** — a new tab gets a copy at open time, then
  the two diverge.

## Code

```js
// localStorage: persist a preference across visits
localStorage.setItem("theme", "dark");
const theme = localStorage.getItem("theme") ?? "light";

// Objects must be serialized — and parse defensively
function loadDraft() {
  try {
    return JSON.parse(localStorage.getItem("draft")) ?? {};
  } catch {
    return {}; // corrupted or hand-edited value
  }
}
localStorage.setItem("draft", JSON.stringify({ title: "Notes" }));

// sessionStorage: survives reload, dies with the tab
sessionStorage.setItem("checkoutStep", "2");

// Cookie (set by server, preferred for auth):
// Set-Cookie: session=abc; HttpOnly; Secure; SameSite=Lax; Path=/

// IndexedDB: async, for larger structured/offline data
const request = indexedDB.open("app-db", 1);
request.onupgradeneeded = () => {
  request.result.createObjectStore("records", { keyPath: "id" });
};
```

## Rule of thumb

Preferences and small UI state → localStorage. Per-tab flow state →
sessionStorage. Auth/session → `HttpOnly` cookie. Large, structured, or
offline data → IndexedDB (or Cache Storage for HTTP responses via a service
worker). Never put secrets in localStorage — XSS reads it all.
