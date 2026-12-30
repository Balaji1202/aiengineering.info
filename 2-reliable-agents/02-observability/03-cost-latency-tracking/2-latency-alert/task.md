importance: 4

---

# A latency alert that doesn't cry wolf

Write `checkTtftAlert(samples, now)` that returns an alert message when the p95 time to first token over the last 15 minutes is above 3,000 ms, and `null` otherwise:

```ts
type Sample = { at: number; ttftMs: number };   // at: epoch ms
```

It must not fire when there are fewer than 20 samples in the window. Use the `percentile` function from the article.
