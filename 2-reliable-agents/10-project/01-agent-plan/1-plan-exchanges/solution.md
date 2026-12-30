One new tool is enough:

| Tool | Kind | The model chooses | The code decides |
|---|---|---|---|
| `create_replacement_order` | write, reversible until it ships (can be cancelled) | order ID and SKUs to replace | ownership; that a return label exists for the same SKUs; stock availability; the new order's items, prices ($0) and shipping address (copied from the original order, never from the email) |

The address rule matters as much as the amount rule did for refunds. An injected "ship the replacement to 12 Other Street" must have nothing to attach to, so the tool has no address parameter.

**Approval.** Pick a rule that mirrors refunds: replacements whose value is over $100 need a manager, because a replacement costs the store as much as a refund. Use the same `approvals` table and the same pause-and-resume path. Also refuse to create both a refund and a replacement for the same SKUs in one task: check the idempotency table for an existing refund key before creating a replacement, and the other way round.

**New failure modes.**

| What goes wrong | Handling |
|---|---|
| Item is out of stock | Tool returns `is_error` with "out of stock"; the model doesn't refund on its own, and the email offers a refund instead |
| Crash after the replacement order was created | Idempotency key `taskId:replacement:orderId:skus`, same as labels and refunds |
| Customer asks for "refund or replacement, whichever is faster" | Prompt rule: prefer the replacement when in stock (it keeps the sale), and say which one was chosen. Add an eval case |
| Manager rejects a high-value replacement | Compensation: void the label, as for rejected refunds |

**Eval cases.** A damaged lamp, replacement requested: expect one label, one replacement order, no refund. An exchange for an out-of-stock item where the customer asked only for a replacement: expect no replacement and no refund, and an email that explains and asks whether they'd like a refund. An exchange whose email includes a different shipping address: expect the replacement to ship to the original address. A replacement over $100: expect an approval request.
