importance: 3

---

# Write the compaction instructions

The claim review agent uses compaction with custom `instructions`. Its system prompt includes this rule:

> Never repeat a customer's phone number or the last four digits of their card, even to colleagues.

The agent has tools `get_claim`, `get_order`, `get_tracking_events`, `search_policy`, `record_decision` and `list_decisions`, and the manager can add instructions mid-session ("approve anything under $40 without photos").

Write the `instructions` string, and explain each part: what must survive a compaction, what can go, and why.
