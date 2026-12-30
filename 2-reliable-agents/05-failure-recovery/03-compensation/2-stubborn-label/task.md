importance: 3

---

# A stubborn label

In the article's example, `shipping.voidLabel` always succeeds. Change the stub so the carrier API fails twice with `"carrier API 503"` and succeeds on the third call:

```ts
let voidAttempts = 0;
const shipping = {
  async createLabel(orderId: string) { return `L-${orderId}`; },
  async voidLabel(labelId: string) {
    voidAttempts++;
    if (voidAttempts < 3) throw new Error("carrier API 503");
  },
};
```

With the article's `runSaga`, the result is now `needs_human`. Change `runSaga` so compensations are retried with exponential backoff, up to 4 attempts, before the saga gives up. The run should end with `compensated` after 3 void attempts.
