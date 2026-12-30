importance: 5

---

# Reads together, writes in order

The model sometimes returns read-only calls and calls with side effects in the same turn, for example `create_return_label`, `get_order`, `issue_refund` and `search_policy`.

Write `runToolCalls(calls)` that:

- runs the read-only calls concurrently,
- runs the calls with side effects one at a time, in the order the model gave them,
- returns one `tool_result` per call, in the original order, with `is_error: true` for unknown tools and thrown errors.

Mark each tool as read-only or not in its definition. Use fake tools with `setTimeout` delays and log when each one starts, so you can see the schedule.
