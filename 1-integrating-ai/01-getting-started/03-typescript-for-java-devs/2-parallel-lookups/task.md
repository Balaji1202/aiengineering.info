importance: 4

---

# Look up orders in parallel

A customer's email mentions three orders. Write `totalOf(ids)` that fetches all of them **concurrently** with the `fetchOrder` function below and returns the sum of their totals. If any lookup fails, `totalOf` should reject.

```ts
type Order = { id: string; total: number };

const ORDERS: Record<string, Order> = {
  "A-10234": { id: "A-10234", total: 189 },
  "A-10871": { id: "A-10871", total: 75 },
  "A-10302": { id: "A-10302", total: 899 },
};

async function fetchOrder(id: string): Promise<Order> {
  await new Promise((resolve) => setTimeout(resolve, 100));   // simulate a network call
  const order = ORDERS[id];
  if (!order) {
    throw new Error(`Order ${id} not found`);
  }
  return order;
}
```

The Java version would use `CompletableFuture.allOf`. Three lookups should take about 100 ms in total, not 300 ms.
