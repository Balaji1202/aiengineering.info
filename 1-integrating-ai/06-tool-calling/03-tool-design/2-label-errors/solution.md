```ts
const DAY = 24 * 60 * 60 * 1000;

// Returns an error message for the model, or null if a label can be created
function returnLabelError(order: Order, skus: string[], today: Date): string | null {
  if (order.status !== "delivered" || !order.deliveredAt) {
    return `Order ${order.id} is "${order.status}", not delivered, so it can't be returned yet. ` +
      "If it hasn't arrived, help the customer with the shipment instead.";
  }

  const unknown = skus.filter((sku) => !order.items.some((item) => item.sku === sku));
  if (unknown.length > 0) {
    const valid = order.items.map((item) => `${item.sku} (${item.name})`).join(", ");
    return `Not in order ${order.id}: ${unknown.join(", ")}. Its items are: ${valid}.`;
  }

  const finalSale = order.items.filter((item) => skus.includes(item.sku) && item.finalSale);
  if (finalSale.length > 0) {
    return `Final sale, can't be returned: ${finalSale.map((item) => item.name).join(", ")}. ` +
      "Tell the customer; don't create a label for these items.";
  }

  const days = Math.floor((today.getTime() - new Date(order.deliveredAt).getTime()) / DAY);
  if (days > 30) {
    return `Order ${order.id} was delivered ${days} days ago; the return window is 30 days. ` +
      "If the item is damaged or defective, the customer may still qualify: check search_policy, or escalate to a person.";
  }
  return null;
}
```

Output:

```
null
Not in order A-10234: TBL-OAK-L. Its items are: TBL-OAK-S (Oak side table), CSH-BLU-2 (Blue cushion set).
Final sale, can't be returned: Blue cushion set. Tell the customer; don't create a label for these items.
Order A-10234 was delivered 48 days ago; the return window is 30 days. If the item is damaged or defective, the customer may still qualify: check search_policy, or escalate to a person.
Order A-10234 is "shipped", not delivered, so it can't be returned yet. If it hasn't arrived, help the customer with the shipment instead.
```

Each message gives the model what it needs for the next step. The unknown-SKU error lists the valid SKUs, so the model can correct a near-miss like `TBL-OAK-L` without another `get_order` call. The final-sale error tells it what *not* to do. The 30-day error points to a possible exception instead of a flat no.

`today` is a parameter rather than `new Date()` inside the function. That keeps the function easy to test, and it's a habit worth having for anything time-dependent.

These checks run in your code, before the label is created, whatever the model believes about the order. The error message is guidance; the check is the rule.
