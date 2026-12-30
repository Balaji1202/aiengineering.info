Add a `cancellation` category. Folding cancellations into `returns` looks tempting, but they're handled differently: a cancellation is only possible while the order is still `processing`, it needs a fast answer before the order ships, and it goes to a different team (the warehouse can still stop it). Folding it in would hide those tickets in a slower queue.

New labeling guide rows:

| Category | Covers |
|---|---|
| `cancellation` | The customer wants to cancel an order, whatever its status |

| Urgency | When |
|---|---|
| `high` | add: a cancellation for an order that is still `processing` |

The third email mentions a chargeback, which is already a `high` signal. It's still a `cancellation`: the category says what the customer wants, the urgency says how fast to act.

What else changes, in one commit:

- `CATEGORIES` in `types.ts` (the schema the model must follow).
- The category list in `classifyPrompt`, and `PROMPT_VERSION`.
- `QUEUE_BY_CATEGORY` in `route.ts`. TypeScript reports the missing key, because the map is typed `Record<Classification["category"], Queue>`. That's a good reason to type maps this way.
- `NEEDS_ORDER` in `route.ts`: cancellations need an order.
- The stub's keyword rules, if you use them as a baseline.
- New eval cases: the three emails above plus a few near misses ("can I return it?" after delivery is still `returns`). Then re-run the eval to check the new category didn't pull cases away from `returns` or `billing`.

The urgency rule depends on the order's status, which the classifier doesn't know: it sees only the email. Either let routing raise the priority in code after the order lookup, or accept that the classifier marks all cancellations `high`. The code rule is more precise and easy to unit-test.
