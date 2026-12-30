importance: 4

---

# Survive a payment outage

Set `services.inspect.failures.refundsDown = true` and run the lamp ticket (T-6001). The refund throws, `runTask` throws, and the task is left `running` at its last checkpoint. The worker retries it the next time it starts, which might be hours away.

Write `runWithRetries(deps, taskId, attempts = 3, baseDelayMs = 200)` in `src/retry.ts`:

- It calls `runTask`. If that throws, it waits (exponential backoff) and calls it again.
- After the last attempt it marks the task `failed`, with the error in `result`, so a person sees it.
- A retry must not create a second label.

Test two outages: one that ends after 300 ms, and one that lasts longer than all the retries.
