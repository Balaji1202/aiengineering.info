importance: 4

---

# Return part of a line

Sam bought two linen pillows on order A-10871 and wants to send back one. Today the tools take a list of SKUs, so the agent can only return (and refund) both.

Change `create_return_label` and `issue_refund` to take a list of items with quantities:

```json
{ "order_id": "A-10871", "items": [{ "sku": "PIL-014", "qty": 1 }], "reason": "changed_mind" }
```

Requirements:

- The refund amount is still computed in code: price times the returned quantity.
- A quantity below 1, above the ordered quantity, or not a whole number is rejected with a message the model can act on.
- Idempotency keys and the label check in `issue_refund` must include the quantities. Returning one pillow and, in the same task, a different quantity is a different action.

Test it with a scripted model that first asks for 3 pillows, then for 1.
