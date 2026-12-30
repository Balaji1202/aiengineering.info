```ts
async function totalOf(ids: string[]): Promise<number> {
  const orders = await Promise.all(ids.map((id) => fetchOrder(id)));
  return orders.reduce((sum, order) => sum + order.total, 0);
}

const started = Date.now();
console.log(await totalOf(["A-10234", "A-10871", "A-10302"]));   // 1163
console.log(Date.now() - started < 200 ? "took about 100 ms" : "too slow");

try {
  await totalOf(["A-10234", "A-99999"]);
} catch (error) {
  console.log(error instanceof Error ? error.message : error);   // Order A-99999 not found
}
```

`ids.map((id) => fetchOrder(id))` starts all three lookups immediately and gives back an array of Promises. `Promise.all` waits for all of them and resolves to an array of results in the same order as the input, or rejects as soon as any one of them rejects.

A loop with `await` inside would also work, but it would wait for each lookup before starting the next, taking about 300 ms.

If you want every result even when some fail (for example, to tell the customer which order IDs weren't found), use `Promise.allSettled`, which never rejects and gives you a `{ status, value | reason }` for each Promise.
