importance: 4

---

# Retry with backoff

The article's `failJob` puts a failed job straight back in the queue, so it's retried at once. When the model API is overloaded (529) or rate-limited (429), an immediate retry usually fails again and adds to the load.

Add a delay:

1. Add a `run_after` column (epoch ms) to the `jobs` table, defaulting to 0.
2. Write `failJobWithBackoff(db, id, error, maxAttempts, baseMs = 30_000)`. After the first failed attempt, the job waits `baseMs`; after the second, twice that; then four times, and so on. Add a little random jitter. When the job has used up its attempts, mark it `failed`.
3. Write `claimReadyJob(db, leaseMs)`, like `claimJob`, but it must not claim a queued job before its `run_after`.

Give both functions an optional `now` parameter, so you can test them without waiting.
