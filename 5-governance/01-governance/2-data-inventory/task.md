importance: 3

---

# Inventory the returns agent

Project 2 builds a returns agent with these tools: `get_order`, `search_policy`, `create_return_label`, `issue_refund` (needs a manager's approval over $100) and `send_email`. It stores checkpoints in a database, sends traces to a tracing backend, and has a regression eval set in CI.

Write a data inventory for it, in the format of the table in the article: what data flows to which system, where it's stored, and for how long. Then list two things you'd change in the design because of what the inventory shows.
