importance: 3

---

# One server or three?

Larkspur's three AI features (ticket triage, the support team's chat assistant, and the returns agent) need these capabilities:

- triage: `get_order`, `search_policy`
- chat assistant: `get_order`, `find_orders_by_email`, `search_policy`
- returns agent: `get_order`, `search_policy`, `create_return_label`, `issue_refund`, `send_email`

The orders team owns the orders database and the label and refund integrations. The support-operations team owns the policy documents and the email system.

Sketch how you'd group these tools into MCP servers. For each server, say who owns it, which transport it uses, and which application connects to it.
