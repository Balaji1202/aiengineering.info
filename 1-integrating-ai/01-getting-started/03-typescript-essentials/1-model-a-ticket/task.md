importance: 5

---

# Model a triaged ticket

Larkspur's support system stores tickets with five string fields: `id`, `from`, `subject`, `body` and `receivedAt`. After triage, a ticket also has an urgency (`low`, `normal` or `high`) and, if the customer mentioned one, an order ID.

Write the types in the style of this course: no `enum`, no classes for data. Then write a function `needsCallback(ticket)` that returns `true` when a triaged ticket is high urgency *and* has an order ID. Check that it returns `true` for a high-urgency ticket with an order ID and `false` when the order ID is missing.
