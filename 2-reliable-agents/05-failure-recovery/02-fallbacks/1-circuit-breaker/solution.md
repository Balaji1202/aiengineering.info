```ts
class CircuitBreaker {
  failures: number[] = [];   // times of recent failures
  openUntil = 0;
  maxFailures: number;
  windowMs: number;
  cooldownMs: number;

  constructor(maxFailures: number, windowMs: number, cooldownMs: number) {
    this.maxFailures = maxFailures;
    this.windowMs = windowMs;
    this.cooldownMs = cooldownMs;
  }

  isOpen(now = Date.now()) {
    return now < this.openUntil;
  }

  recordSuccess() {
    this.failures = [];
  }

  recordFailure(now = Date.now()) {
    this.failures = this.failures.filter((t) => now - t < this.windowMs);
    this.failures.push(now);
    if (this.failures.length >= this.maxFailures) {
      this.openUntil = now + this.cooldownMs;   // skip the primary for a while
      this.failures = [];
    }
  }
}

const MODELS = ["claude-opus-5-6", "claude-sonnet-5-6"];
const breakers = new Map(MODELS.map((m) => [m, new CircuitBreaker(3, 60_000, 30_000)]));

async function callWithBreakers(call: (model: string) => Promise<string>) {
  let lastError: unknown = new Error("every model's breaker is open");
  for (const model of MODELS) {
    const breaker = breakers.get(model)!;
    if (breaker.isOpen()) {
      console.log(`${model}: breaker open, skipped`);
      continue;
    }
    try {
      const result = await call(model);
      breaker.recordSuccess();
      return result;
    } catch (err) {
      breaker.recordFailure();
      lastError = err;
    }
  }
  throw lastError;
}

// ... the stub from the task ...

for (let i = 1; i <= 5; i++) {
  console.log(`request ${i}:`, await callWithBreakers(stub));
}
console.log(`primary was called ${primaryCalls} times`);
```

Output:

```
request 1: answer from claude-sonnet-5-6
request 2: answer from claude-sonnet-5-6
request 3: answer from claude-sonnet-5-6
claude-opus-5-6: breaker open, skipped
request 4: answer from claude-sonnet-5-6
claude-opus-5-6: breaker open, skipped
request 5: answer from claude-sonnet-5-6
primary was called 3 times
```

After the third failure the breaker opens, and requests 4 and 5 go straight to the fallback without waiting on the primary.

When the cooldown ends, the next request tries the primary again. If it succeeds, `recordSuccess` clears the count; if it fails, the count starts again. Production breakers often allow only one trial request during this "half-open" state, so a still-broken primary isn't hit by a burst of traffic.

This breaker keeps its state in memory, so each server process learns about the outage on its own. With many processes, that's usually acceptable; if not, keep the counts in a shared store such as Redis.
