```ts
function checkRefund(request: RefundRequest, order: Order): string[] {
  const problems: string[] = [];

  if (request.orderId !== order.id) {
    problems.push(`orderId: "${request.orderId}" is not the order being processed (${order.id}).`);
  }
  if (order.status !== "delivered") {
    problems.push(`The order is "${order.status}". Only delivered orders can be refunded.`);
  }

  const item = order.items.find((i) => i.sku === request.sku);
  if (!item) {
    const skus = order.items.map((i) => i.sku).join(", ");
    problems.push(`sku: "${request.sku}" is not in this order. The order contains: ${skus}.`);
    return problems;   // the remaining checks need the item
  }
  if (request.qty < 1 || request.qty > item.qty) {
    problems.push(`qty: must be between 1 and ${item.qty} for ${item.sku}, got ${request.qty}.`);
  }
  const qty = Math.min(Math.max(request.qty, 0), item.qty);
  const maxAmount = qty * item.price;
  if (request.amount <= 0 || request.amount > maxAmount) {
    problems.push(`amount: must be more than 0 and at most ${maxAmount} (${qty} x ${item.price}), got ${request.amount}.`);
  }
  return problems;
}
```

Output:

```
[]
[
  'qty: must be between 1 and 2 for LMP-BRS-T, got 3.',
  'amount: must be more than 0 and at most 128 (2 x 64), got 192.'
]
[
  'sku: "LMP-BLK-T" is not in this order. The order contains: LMP-BRS-T.'
]
[
  'orderId: "A-10817" is not the order being processed (A-10871).',
  'amount: must be more than 0 and at most 128 (2 x 64), got 140.'
]
```

Every message names the field, says what's allowed, and gives the value that was received. That's what lets a repair message work: "the order contains LMP-BRS-T" gives the model the information it needs to fix the SKU instead of guessing again.

The function returns early when the SKU isn't found, because the quantity and amount checks need the item. Collecting all the other problems at once means a single repair round can fix several fields.

Notice which problems a repair can fix. A mistyped SKU or an amount that doesn't add up: yes, the information is in the email and the order. An order that hasn't been delivered: no. That's a fact about the world, so the right response is to stop and tell a person, not to ask the model again.
