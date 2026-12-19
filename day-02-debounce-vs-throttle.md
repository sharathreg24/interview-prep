# Day 2: Debounce vs Throttle

## Debounce
Wait until calls stop for delay, then run once. Search input, resize end.

```js
function debounce(fn, delay){ let t; return (...args)=>{ clearTimeout(t); t=setTimeout(()=>fn(...args),delay); }; }
```

## Throttle
Run at most once per interval. Scroll, mousemove.

```js
function throttle(fn, delay){ let last=0; return (...args)=>{ const now=Date.now(); if(now-last>=delay){ last=now; fn(...args); } }; }
```

## Rule of thumb
Debounce = after pause. Throttle = steady rate.
