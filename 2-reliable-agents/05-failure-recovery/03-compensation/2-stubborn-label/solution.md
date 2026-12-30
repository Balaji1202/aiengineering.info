Add a retry helper, and use it for compensations:

```ts
import { setTimeout as sleep } from "node:timers/promises";

async function retryWithBackoff(fn: () => Promise<void>, attempts: number) {
  for (let i = 1; ; i++) {
    try {
      return await fn();
    } catch (err) {
      if (i >= attempts) throw err;
      await sleep(100 * 2 ** i);   // 200, 400, 800 ms here; use seconds in production
    }
  }
}

// inside runSaga, in the compensation loop:
await retryWithBackoff(() => prev.compensate!(ctx), 4);
```

Output:

```
compensated (void attempts: 3)
ok      create_return_label
FAILED  issue_refund: card network unavailable
undone  create_return_label
```

Retrying a compensation is only safe because voiding a label is idempotent: if the first "failed" call actually voided the label, the next call must succeed, not fail with "label not found". Check that with the carrier's API, or treat "already voided" as success in your wrapper.

In production the waits should be seconds or minutes, not milliseconds, and a saga that waits that long should do it from a durable job (see [Long-running tasks](info:long-running-tasks)), not inside a web request.
