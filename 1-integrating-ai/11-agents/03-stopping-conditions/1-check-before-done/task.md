importance: 5

---

# Check before accepting "done"

Customers often ask about a specific order, and sometimes the agent answers "your order has probably shipped" without looking it up.

Add a done check to `runAgent` in `guarded-agent.ts`:

- Find every order ID (`A-` followed by five digits) in the task.
- Track which order IDs the agent has passed to `get_order`.
- On `end_turn`, if any order ID from the task wasn't looked up, send the model one message telling it to look them up, and continue.
- If it ends its turn again without looking them up, stop with a status of `"stopped"` and a reason naming the missing IDs.

Test it with `fakeClaude`: one model that answers lazily, then looks up the order when reminded; and one that never looks it up.
