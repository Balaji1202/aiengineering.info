importance: 5

---

# Check a refund request

A model reads customer emails and extracts refund requests in this shape:

```ts
type RefundRequest = { orderId: string; sku: string; qty: number; amount: number };
```

Before anything is refunded, the request must agree with the order in Larkspur's database:

```ts
type Order = {
  id: string;
  items: { sku: string; name: string; qty: number; price: number }[];
  total: number;
  status: "processing" | "shipped" | "delivered" | "returned";
};
```

Write `checkRefund(request: RefundRequest, order: Order): string[]` that returns a list of problems, written so the model could fix them. An empty list means the request is fine. Check that:

- the order ID matches the order;
- the order has been delivered;
- the SKU is in the order (if not, say which SKUs are);
- the quantity is between 1 and the quantity ordered;
- the amount is positive and no more than quantity × price.

Test it with:

```ts
const order: Order = {
  id: "A-10871",
  items: [{ sku: "LMP-BRS-T", name: "Brass table lamp", qty: 2, price: 64 }],
  total: 128,
  status: "delivered",
};

console.log(checkRefund({ orderId: "A-10871", sku: "LMP-BRS-T", qty: 1, amount: 64 }, order));
console.log(checkRefund({ orderId: "A-10871", sku: "LMP-BRS-T", qty: 3, amount: 192 }, order));
console.log(checkRefund({ orderId: "A-10871", sku: "LMP-BLK-T", qty: 1, amount: 64 }, order));
console.log(checkRefund({ orderId: "A-10817", sku: "LMP-BRS-T", qty: 2, amount: 140 }, order));
```
