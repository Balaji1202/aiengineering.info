```ts
type Reservation = { ok: true } | { ok: false; retryAfterMs: number };

class TenantBudget {
  private used = new Map<string, number>();
  private windowStart = 0;
  private limit: number;
  private windowMs: number;

  constructor(limit: number, windowMs: number) {
    this.limit = limit;
    this.windowMs = windowMs;
  }

  private roll(now: number): void {
    if (now - this.windowStart >= this.windowMs) {
      this.used.clear();
      this.windowStart = now;
    }
  }

  tryReserve(tenant: string, estimatedTokens: number, now = Date.now()): Reservation {
    if (estimatedTokens > this.limit) {
      throw new Error(`Request of ${estimatedTokens} tokens can never fit a ${this.limit}-token budget`);
    }
    this.roll(now);
    const used = this.used.get(tenant) ?? 0;
    if (used + estimatedTokens > this.limit) {
      return { ok: false, retryAfterMs: this.windowStart + this.windowMs - now };
    }
    this.used.set(tenant, used + estimatedTokens);
    return { ok: true };
  }
}

const budget = new TenantBudget(10_000, 60_000);
const t0 = 1_000_000;

console.log(budget.tryReserve("larkspur-us", 8_000, t0));            // { ok: true }
console.log(budget.tryReserve("larkspur-us", 4_000, t0 + 20_000));   // { ok: false, retryAfterMs: 40000 }
console.log(budget.tryReserve("larkspur-us", 4_000, t0 + 60_000));   // { ok: true }  (new window)

const result = budget.tryReserve("larkspur-us", 9_000, t0 + 61_000);
if (!result.ok) {
  const seconds = Math.ceil(result.retryAfterMs / 1000);
  console.log(`429, Retry-After: ${seconds}`);                        // 429, Retry-After: 59
}
```

`Reservation` is a discriminated union on `ok`. Inside `if (!result.ok)`, TypeScript knows `retryAfterMs` exists; outside, reading it is a compile error. That's the same narrowing you use on content blocks ([TypeScript essentials](info:typescript-essentials#discriminated-unions-and-narrowing)).

Round the header *up* (`Math.ceil`): a client that retries a fraction of a second early just gets another 429.

The "can never fit" case is worth the extra lines. Without it, a client with an oversized request would wait, retry, wait, and retry forever. An error tells the caller to split the work or ask for a bigger budget.

A fixed window like this one is the simplest scheme. Sliding windows or token buckets smooth out bursts at window boundaries; the interface (`tryReserve` returning when to come back) stays the same.
