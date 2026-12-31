# Day 20 — CORS and Preflight Requests

CORS (Cross-Origin Resource Sharing) is a browser-enforced relaxation of the
same-origin policy. The server opts in with response headers; the browser
decides whether frontend JavaScript may read the response. CORS is not
authentication — a non-browser client ignores it entirely.

## Simple vs. preflighted requests

A request is "simple" (no preflight) only if it uses GET/HEAD/POST, has only
CORS-safelisted headers, and its Content-Type is one of
`application/x-www-form-urlencoded`, `multipart/form-data`, or `text/plain`.

Anything else — e.g. `PUT`/`DELETE`, an `Authorization` header, or
`Content-Type: application/json` — triggers a preflight: the browser first
sends an `OPTIONS` request asking permission, and only sends the real
request if the response allows that origin, method, and headers.

## Server side (Node/Express)

```js
const allowed = new Set(["https://app.example.com"]);

app.use((req, res, next) => {
  const origin = req.headers.origin;
  if (origin && allowed.has(origin)) {
    res.setHeader("Access-Control-Allow-Origin", origin); // echo, don't use "*"
    res.setHeader("Access-Control-Allow-Credentials", "true");
    res.setHeader("Vary", "Origin"); // caches must not mix origins
  }
  if (req.method === "OPTIONS") {
    res.setHeader("Access-Control-Allow-Methods", "GET,POST,PUT,DELETE");
    res.setHeader("Access-Control-Allow-Headers", "Content-Type, Authorization");
    res.setHeader("Access-Control-Max-Age", "86400"); // cache preflight 1 day
    return res.sendStatus(204);
  }
  next();
});
```

## Client side

```js
// Cookies cross-origin only with credentials: "include", and then the
// server must echo the exact origin — "*" is rejected with credentials.
const res = await fetch("https://api.example.com/me", {
  credentials: "include",
  headers: { "Content-Type": "application/json" }, // forces a preflight
});
```

## Interview traps

- A CORS error in the console often means the request actually reached the
  server; the browser blocked reading the response. Check server logs before
  assuming nothing happened — important for non-idempotent POSTs.
- `Access-Control-Allow-Origin: *` plus credentials is invalid; echo the
  specific origin and send `Vary: Origin`.
- Preflight failures are usually a missing method/header in the allow lists,
  or the `OPTIONS` route being swallowed by auth middleware.

## Rule of thumb

Simple requests go straight through; anything custom asks first with
`OPTIONS`. Allowlist exact origins, echo them back, and never treat CORS as
a security boundary for the API itself.
