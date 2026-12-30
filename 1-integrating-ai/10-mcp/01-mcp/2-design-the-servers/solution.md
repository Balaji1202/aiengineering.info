Group tools by **who owns the system behind them**, and keep risky actions separate from read-only lookups:

| Server | Owner | Tools | Used by |
|---|---|---|---|
| `larkspur-orders` | Orders team | `get_order`, `find_orders_by_email` | all three apps |
| `larkspur-returns` | Orders team | `create_return_label`, `issue_refund` | returns agent only |
| `larkspur-support` | Support ops | `search_policy`, `send_email` | `search_policy` for all three, `send_email` for the returns agent |

All three are shared by several applications and run as services, so they use **Streamable HTTP** with authentication.

Why split `larkspur-returns` from `larkspur-orders`? Least privilege. The triage pipeline and the chat assistant never need to issue refunds, so they shouldn't connect to a server that can. With a single server, every client could at least see, and possibly call, `issue_refund`. Splitting also lets the orders team grant the returns server's credentials more carefully. [Least privilege](info:least-privilege) goes deeper.

`send_email` is the same kind of risk as refunds. You could move it to its own server too; at minimum, the support server's authorization should only allow the returns agent's credentials to call it.

Other reasonable answers exist. The test of a good design: each team can change its own server without coordinating with the others, and no application can reach a side effect it doesn't need.
