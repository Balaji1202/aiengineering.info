```ts
async function issueRefund(orderId: string, amount: number) {
  const key = `refund:${orderId}`;   // the same key every time we try this refund
  try {
    const refund = await Promise.race([
      paymentsIssueRefund(key, orderId, amount),
      sleep(2_000).then(() => { throw new Error("timeout"); }),
    ]);
    return { status: "issued", refundId: refund.id };
  } catch {
    // We don't know if it happened. Ask before we say anything.
    for (let attempt = 0; attempt < 5; attempt++) {
      const found = await paymentsFindRefund(key);
      if (found) return { status: "issued", refundId: found.id };
      await sleep(1_000);
    }
    return { status: "unknown", message: "Refund outcome unknown; flagged for a human to check." };
  }
}

console.log(await issueRefund("A-10234", 89));   // { status: 'issued', refundId: 'R-1' }
```

The first lookup, right after the timeout, finds nothing: the payments service is still working. The second lookup, a second later, finds the refund.

Three choices make this safe:

- **A stable idempotency key.** The key comes from the order, not from a random value per attempt, so a retry by the model or a resume after a crash can't create a second refund. [Idempotency](info:idempotency) covers how to choose keys.
- **Check, don't guess.** After a timeout, the tool asks the payments service what happened.
- **A third answer.** If it still can't tell, it says `unknown` instead of `failed`. Your code should then hold the task for a person, not let the model try again.

The 2-second limit uses `Promise.race` because the stub doesn't take an `AbortSignal`. With a real HTTP client, pass `AbortSignal.timeout(2_000)` instead, as the article shows.
