A reasonable inventory (your retention periods will differ; the point is to have an answer for every row):

| Data | Sent to | Stored in | Kept for |
|---|---|---|---|
| Customer's return request (name, email, message) | Model provider, in the prompt | Ticket database | Per support policy |
| Order record (items, prices, address) | Model provider, as a tool result | Orders database | Per finance rules |
| Policy excerpts | Model provider, as a tool result | Vector store | Until replaced |
| Shipping address | Carrier API, via `create_return_label` | Carrier; label records | Per carrier terms; per shipping records policy |
| Refund amount and order ID | Payment provider, via `issue_refund` | Payments; audit log | Per finance rules; audit log long-term |
| Approval decisions | Approval queue | Audit log | Long-term |
| Email to the customer | Email provider, via `send_email` | Email provider; ticket database | Per support policy |
| Full message history, tool inputs and results | Checkpoint database | Checkpoints | Until the task ends, plus a short grace period |
| Prompts, responses and tool calls | Tracing backend | Traces | e.g. 30 days |
| Example requests and expected actions | CI | Git repository (eval set) | Indefinitely |

Design changes the inventory suggests:

1. **The order record carries more than the agent needs.** The full shipping address goes into every prompt and every trace, but only `create_return_label` needs it, and it can look the address up itself. Make `get_order` return the items, dates, status and total, and leave the address out. Less personal data in prompts, traces and checkpoints.
2. **The eval set is kept forever in git**, so it must not contain real customers. Build it from synthetic or anonymized requests ([Eval datasets](info:eval-datasets)).
3. **Checkpoints and traces duplicate the whole conversation.** Give both an expiry enforced by a scheduled job, and make sure a deletion request reaches them.
4. **The `send_email` tool can send data outside the company.** Restrict recipients to the customer on the order ([Least privilege](info:least-privilege)), so a prompt injection can't make it send order details elsewhere ([Data leakage](info:data-leakage)).

Any two of these are a good answer. What matters is that the inventory turned vague worries into specific changes.
