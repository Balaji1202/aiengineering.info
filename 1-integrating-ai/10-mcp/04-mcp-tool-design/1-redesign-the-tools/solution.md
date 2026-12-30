**What's wrong:**

- `db` gives the model the whole database. Any mistake or prompt injection can read every customer's data, and the `readOnlyHint: true` is just a claim: nothing stops `DELETE FROM orders`.
- `api` is the same problem over HTTP: any method, any path. The host can't tell a harmless `GET` from a `POST /refunds`, so it can't ask for approval selectively.
- Both force the model to know your schema and API paths, and to chain several calls for one question.
- `refund` has a one-word description, cryptic parameter names, no required fields, no annotations, and nothing about the $100 rule. Is `amt` in dollars or cents? Is `id` an order ID or a payment ID?

**A better tool set:**

| Tool | Input | Annotations | Description (abridged) |
|---|---|---|---|
| `get_order` | `orderId` (pattern `A-\d{5}`) | read-only | Status, items, total, dates and the final-sale flag for one order. |
| `check_return_eligibility` | `orderId` | read-only | Whether the order can be returned today, and why not if it can't (outside 30 days, final sale, not delivered yet). |
| `create_return_label` | `orderId`, `skus` (array) | not read-only, not destructive, idempotent | Creates a prepaid return label for the listed items and returns its URL. Calling it again for the same items returns the same label. |
| `issue_refund` | `orderId`, `amountUsd` (number, > 0), `reason` | not read-only, destructive, idempotent | Refunds to the original payment method. Refunds over $100 are queued for a manager's approval and return `pending_approval`. |

Notes on the choices:

- `check_return_eligibility` moves the date math and the rules into code. The model is bad at counting days, and the policy should be enforced in one place, not re-derived by every prompt.
- The $100 rule is enforced **in `issue_refund`'s code**, not only in the description. The description tells the model what will happen; the code makes sure it happens, even if the model is tricked.
- `idempotentHint: true` on the write tools is only true if you build them that way, for example by keying each label and refund on the order ID and items. See [Idempotency](info:idempotency).
- Lookups and actions could also live on separate servers, so read-only applications such as triage never connect to the one that can issue refunds.
