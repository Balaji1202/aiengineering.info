In `policy.ts`, add an item type, check quantities, and price by quantity:

```ts
export type ReturnItem = { sku: string; qty: number };

export function checkReturn(order: Order, items: ReturnItem[], reason: ReturnReason, today: Date): Eligibility {
  // ...delivery and window checks unchanged...
  for (const { sku, qty } of items) {
    const item = order.items.find((i) => i.sku === sku);
    if (!item) return { ok: false, reason: `SKU ${sku} is not part of order ${order.id}.` };
    if (item.finalSale) return { ok: false, reason: `${item.name} is final sale and can't be returned.` };
    if (!Number.isInteger(qty) || qty < 1 || qty > item.qty) {
      return { ok: false, reason: `Quantity ${qty} for ${sku} must be between 1 and ${item.qty}.` };
    }
  }
  return { ok: true, prepaid: reason === "damaged" || reason === "defective" };
}

export function refundAmount(order: Order, items: ReturnItem[]): number {
  return items.reduce((sum, { sku, qty }) => {
    const item = order.items.find((i) => i.sku === sku);
    return sum + (item ? item.price * Math.min(qty, item.qty) : 0);
  }, 0);
}
```

In `tools.ts`, replace the `skus` schema with an `items` schema (nested objects need `additionalProperties: false` too, which the `object` helper adds), and replace `list` with a parser and a key builder:

```ts
const items = {
  type: "array",
  description: "The items being returned, with how many of each",
  items: object({ sku: { type: "string" }, qty: { type: "integer" } }, ["sku", "qty"]),
};

const itemList = (v: unknown): ReturnItem[] => {
  if (!Array.isArray(v) || v.length === 0) throw new ToolError("items must list at least one item.");
  const parsed = v.map((i) => ({ sku: str(i?.sku), qty: Number(i?.qty) }));
  if (new Set(parsed.map((i) => i.sku)).size !== parsed.length) throw new ToolError("List each SKU once.");
  return parsed.sort((a, b) => a.sku.localeCompare(b.sku));
};
// "CHR-310x1,PIL-014x2": the business identity of a set of returned items.
const itemsKey = (items: ReturnItem[]) => items.map((i) => `${i.sku}x${i.qty}`).join(",");
```

Then use `items` in both tool definitions (`required: ["order_id", "items", "reason"]` and `["order_id", "items"]`), call `itemList(args.items)` in `runTool`, and build every key with `itemsKey(items)` instead of `skus.join(",")`: the label key in `createLabel`, the label check and the refund key in `issueRefund`, and the approval summary. The label service still takes SKUs: `(k) => ctx.services.labels.create(orderId, items.map((i) => i.sku), check.prepaid, k)`. Update the stub scripts in `scenarios.ts` to send `items` as well.

Sorting the items before building the key matters: `[pillow, chair]` and `[chair, pillow]` are the same return and must produce the same key.

A scripted run that asks for 3 pillows, then 1, prints:

```
status: done
ok:    {"id":"A-10871","customerEmail":"sam.ortiz@example.com", ...}
error: Return not allowed: Quantity 3 for PIL-014 must be between 1 and 2.
ok:    {"label_id":"LBL-701","prepaid":false}
ok:    {"refund_id":"RF-901","amount":24,"arrives":"5-10 business days"}
ok:    {"sent_to":"sam.ortiz@example.com"}
refunds: [ { refundId: 'RF-901', orderId: 'A-10871', amount: 24 } ]
```

One gap remains: nothing stops a customer from returning one pillow today and two more in a new task next week. The tool can only see its own task's idempotency keys. The real fix belongs in the order system, which should track returned quantities per order line, and the tool should check against it.
