```ts
type Item = { sku: string; name: string; qty: number; price: number };

const RETURN_WINDOW_DAYS = 30;
const DAY_MS = 24 * 60 * 60 * 1000;

function returnableItems(order: Order, today: Date, finalSale: Set<string>): Item[] {
  if (order.status !== "delivered" || !order.deliveredAt) {
    return [];
  }
  const daysSince = Math.floor((today.getTime() - new Date(order.deliveredAt).getTime()) / DAY_MS);
  if (daysSince > RETURN_WINDOW_DAYS) {
    return [];
  }
  return order.items.filter((item) => !finalSale.has(item.sku));
}

const finalSale = new Set(["PIL-LIN-04"]);

console.log(returnableItems(order, new Date("2026-11-20T12:00:00Z"), finalSale).map((i) => i.name));
console.log(returnableItems(order, new Date("2026-12-10T12:00:00Z"), finalSale).map((i) => i.name));
```

```
[ 'Brass floor lamp' ]
[]
```

On November 20 the order is 14 days past delivery, so only the lamp qualifies; the cushions are final sale. On December 10 it's 34 days, and nothing can be returned.

Why a function: the answer depends on date arithmetic and on a lookup in a list of SKUs, both things code does exactly and a model does only usually. As a function, the rule is also testable (write tests for day 30 and day 31), auditable, and changes in one place when the policy changes. The model's job is to explain the result to the customer kindly, which code is bad at.

Notice the subtle edge: is day 30 still inside the window? The function says yes (`daysSince > 30` rejects only from day 31). Whatever your policy says, decide it once in code. A model might decide it differently on different days.
