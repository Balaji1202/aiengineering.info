importance: 4

---

# Helpful errors for create_return_label

Write `returnLabelError(order, skus, today)` for Larkspur's `create_return_label` tool. It returns `null` when a label can be created, and otherwise an error message for the model that explains the problem and suggests what to do next.

Use this order type (note the `finalSale` flag):

```ts
type Order = {
  id: string;
  items: { sku: string; name: string; qty: number; price: number; finalSale?: boolean }[];
  status: "processing" | "shipped" | "delivered" | "returned";
  deliveredAt?: string;
};
```

Cover these cases: the order isn't delivered yet; a SKU isn't in the order; an item is final sale; delivery was more than 30 days ago. Test with:

```ts
const order: Order = {
  id: "A-10234",
  items: [
    { sku: "TBL-OAK-S", name: "Oak side table", qty: 1, price: 189 },
    { sku: "CSH-BLU-2", name: "Blue cushion set", qty: 1, price: 45, finalSale: true },
  ],
  status: "delivered",
  deliveredAt: "2026-12-15",
};
const today = new Date("2026-12-29");

console.log(returnLabelError(order, ["TBL-OAK-S"], today));
console.log(returnLabelError(order, ["TBL-OAK-L"], today));
console.log(returnLabelError(order, ["CSH-BLU-2"], today));
console.log(returnLabelError(order, ["TBL-OAK-S"], new Date("2027-02-01")));
console.log(returnLabelError({ ...order, status: "shipped", deliveredAt: undefined }, ["TBL-OAK-S"], today));
```
