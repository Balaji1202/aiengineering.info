```ts
// Prices per million tokens for claude-opus-5-6 (check the pricing page: prices change)
const INPUT = 4.0;
const CACHE_WRITE = INPUT * 1.25;   // 5-minute cache
const CACHE_READ = INPUT * 0.05;

const prefix = 6_000;   // handbook + instructions, tokens
const ticket = 200;     // per-ticket text, tokens
const calls = 1_000;

const perMillion = (tokens: number, price: number) => (tokens / 1_000_000) * price;

const uncached = calls * perMillion(prefix + ticket, INPUT);
const cached =
  perMillion(prefix, CACHE_WRITE) +                    // first call writes the cache
  (calls - 1) * perMillion(prefix, CACHE_READ) +       // the rest read it
  calls * perMillion(ticket, INPUT);                   // the ticket is never cached

console.log(`without caching: $${uncached.toFixed(2)}`);
console.log(`with caching:    $${cached.toFixed(2)}`);
```

Output:

```
without caching: $24.80
with caching:    $2.03
```

More than 90% of the input cost disappears, because 6,000 of every 6,200 tokens are now billed at the read price. The first call costs slightly *more* than an uncached one (the write premium), and that's paid back on the second call.

Output tokens aren't affected by caching, so they're the same in both cases and left out here. Neither is the per-ticket text: it comes after the breakpoint and is billed at the normal input price every time. That's why the prefix and the varying part need to be separated carefully: only the prefix gets cheaper.
