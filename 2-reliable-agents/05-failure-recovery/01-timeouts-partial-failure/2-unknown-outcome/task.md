importance: 5

---

# The refund that timed out

Here is a stub of Larkspur's payments service. It's slow today: it takes 3 seconds to issue a refund. It also lets you look up a refund by the idempotency key you sent.

```ts
import { setTimeout as sleep } from "node:timers/promises";

const refunds = new Map<string, { id: string; orderId: string; amount: number }>();

async function paymentsIssueRefund(key: string, orderId: string, amount: number) {
  await sleep(3_000);   // slow today; it doesn't know or care that the caller gave up
  if (!refunds.has(key)) {
    refunds.set(key, { id: `R-${refunds.size + 1}`, orderId, amount });
  }
  return refunds.get(key)!;
}

async function paymentsFindRefund(key: string) {
  return refunds.get(key) ?? null;
}
```

Write the `issueRefund(orderId, amount)` tool that the agent calls. It must give up waiting after 2 seconds, but it must never tell the model "the refund failed" when the refund may have gone through.

Calling `await issueRefund("A-10234", 89)` should print `{ status: 'issued', refundId: 'R-1' }`.
