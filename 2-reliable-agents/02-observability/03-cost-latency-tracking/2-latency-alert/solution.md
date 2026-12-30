```ts
import { percentile } from "./percentile.ts";

type Sample = { at: number; ttftMs: number };   // at: epoch ms

export function checkTtftAlert(
  samples: Sample[],
  now: number,
  options = { windowMs: 15 * 60_000, thresholdMs: 3000, minSamples: 20 },
): string | null {
  const recent = samples.filter((s) => now - s.at <= options.windowMs).map((s) => s.ttftMs);
  if (recent.length < options.minSamples) return null;   // too few to trust a p95
  const p95 = percentile(recent, 95);
  return p95 > options.thresholdMs
    ? `TTFT p95 is ${p95} ms over the last ${recent.length} calls (limit ${options.thresholdMs} ms)`
    : null;
}
```

Try it with three situations: normal traffic, traffic where one call in eight is slow, and too little traffic:

```ts
const now = Date.now();
const healthy = Array.from({ length: 40 }, (_, i) => ({ at: now - i * 10_000, ttftMs: 800 + (i % 7) * 60 }));
const slow = healthy.map((s, i) => (i % 8 === 0 ? { ...s, ttftMs: 5200 } : s));
const tooFew = slow.slice(0, 5);

console.log(checkTtftAlert(healthy, now));
console.log(checkTtftAlert(slow, now));
console.log(checkTtftAlert(tooFew, now));
```

```
null
TTFT p95 is 5200 ms over the last 40 calls (limit 3000 ms)
null
```

Notice that the `slow` case fires even though the median is still well under a second: one slow call in eight is enough to move p95. That's the point of alerting on p95: the median would hide it.

The `tooFew` case contains slow calls too, but five samples aren't enough to say anything about a 95th percentile. At night, when traffic is low, this rule keeps a couple of slow requests from paging someone. In production, your metrics backend evaluates rules like this one; the logic is the same.
