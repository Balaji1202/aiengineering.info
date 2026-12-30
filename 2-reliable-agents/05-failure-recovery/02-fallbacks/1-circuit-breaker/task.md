importance: 3

---

# A circuit breaker

During an outage, `createWithFallback` from the article tries the primary model on every request, waits for its retries to fail, and only then goes to the fallback. Every customer pays that delay.

A **circuit breaker** fixes this. It counts recent failures per model; after 3 failures within 60 seconds it "opens" and skips that model for the next 30 seconds.

Write a `CircuitBreaker` class and a `callWithBreakers(call)` function that tries `["claude-opus-5-6", "claude-sonnet-5-6"]` in order, skipping models whose breaker is open. Test it with this stub, sending 5 requests:

```ts
let primaryCalls = 0;
const stub = async (model: string) => {
  if (model === "claude-opus-5-6") {
    primaryCalls++;
    throw new Error("overloaded");
  }
  return `answer from ${model}`;
};
```

All 5 requests should be answered by the Sonnet model, and the primary should be called only 3 times.

Remember the erasable-syntax rule: no constructor parameter properties.
