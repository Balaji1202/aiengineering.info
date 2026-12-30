```ts
const PRICE = { input: 4, cacheWrite: 5, cacheRead: 0.2 };   // $/MTok, claude-opus-5-6
const PREFIX = 3_000;

for (const requests of [1, 2, 3, 10, 100]) {
  const uncached = requests * PREFIX * PRICE.input;
  const cached = PREFIX * PRICE.cacheWrite + (requests - 1) * PREFIX * PRICE.cacheRead;
  console.log(`${String(requests).padStart(3)} requests: uncached $${(uncached / 1e6).toFixed(4)}, cached $${(cached / 1e6).toFixed(4)}`);
}
```

```
  1 requests: uncached $0.0120, cached $0.0150
  2 requests: uncached $0.0240, cached $0.0156
  3 requests: uncached $0.0360, cached $0.0162
 10 requests: uncached $0.1200, cached $0.0204
100 requests: uncached $1.2000, cached $0.0744
```

Caching pays from the second request: one write plus one read (1.25× + 0.05× the input price) is already cheaper than two full-price sends (2×). After that the gap grows fast.

The catch is the TTL. The cache lives five minutes from the last request that used it. A classifier that runs once an hour never finds the cache warm, so every request is a cache *write*, 25% more than not caching at all. For that traffic, either drop the cache marker, batch the hourly work into one burst so later requests read what the first one wrote, or, if gaps are under an hour and you've measured it pays, use the 1-hour TTL (writes at 2× the input price). This is why you verify caching from `usage` in production, not from the code.
