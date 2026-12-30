Retrying the whole function runs every step again. After three attempts the customer can have **three return labels and three emails**, all for one ticket, because steps 2 and 3 ran before the failure each time.

Steps 1 and 4 are model calls with no side effects. Retrying them costs tokens but changes nothing in the world, so they're safe to retry.

Steps 2 and 3 have side effects. They're safe to retry only if they're **idempotent**.

Better designs, from simplest to most robust:

- **Retry steps, not the whole function.** Wrap each model call in its own retry, so a failure in step 4 retries only step 4.
- **Put the fragile step first.** Steps that are likely to fail and have no side effects (model calls) can run before the ones that change the world. Here, step 4 could run before step 2.
- **Make side effects idempotent.** Pass an idempotency key, such as `label-T-5512`, to the label API, and record in your database that the email for ticket `T-5512` was sent; skip it if it was. Then even a full retry does no harm.
- **Record progress.** Save which steps finished, so a retry resumes after the last completed one.

The last two are the subject of [Idempotency](info:idempotency) and [Checkpoints](info:checkpoints).
