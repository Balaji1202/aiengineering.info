| Proposed | Worst case | Replacement |
|---|---|---|
| `run_sql(query)` | Read every customer's personal data; change or delete any row. | `get_order(orderId)`, scoped to the session's customer, returning only the fields the task needs. |
| `http_request(method, url, body)` | Send any data to any server (an attacker's included); call any internal API the server can reach. | `create_return_label(orderId)` and `issue_refund(orderId, amount)`. The tool code knows the carrier and payment URLs and holds the credentials. |
| `send_email(to, subject, body)` | Email private data to anyone; spam or phish in Larkspur's name. | `send_email(subject, body)` with the recipient taken from the customer record, and ideally a template: `send_return_confirmation(orderId)`. |
| `update_order(orderId, fields)` | Set `total: 0`, change the shipping address, mark anything as `returned`. | Specific transitions: `mark_returned(orderId)`, allowed only from `delivered`, and only within the return window. |

The pattern in every row: replace a general tool with one or more business actions, take IDs instead of open-ended values, and fix identity, recipients and endpoints in code.

The replacements also help the model. A tool that does one clear thing is easier to choose correctly than one that can do anything, and your executor can log, limit and require [approval](info:approvals) for exactly the actions that matter.
