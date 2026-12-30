importance: 4

---

# Which items can go back?

Larkspur's policy: items can be returned within 30 days of delivery, except items marked "final sale", which can't be returned at all.

Write `returnableItems(order, today, finalSale)` that returns the items of an order that are eligible for return today. `finalSale` is a `Set` of SKUs. Use the `Order` type from the article.

Test it with this order, where the cushion set is final sale, on November 20 and on December 10:

```ts
const order: Order = {
  id: "A-10377",
  customerEmail: "jon.reyes@example.com",
  customerName: "Jon Reyes",
  items: [
    { sku: "LMP-BRS-01", name: "Brass floor lamp", qty: 1, price: 129 },
    { sku: "PIL-LIN-04", name: "Linen cushion, set of 4", qty: 1, price: 59 },
  ],
  total: 188,
  status: "delivered",
  orderedAt: "2026-11-01T10:00:00Z",
  deliveredAt: "2026-11-06T15:00:00Z",
};
```

Why is this a function and not an instruction in the prompt?
