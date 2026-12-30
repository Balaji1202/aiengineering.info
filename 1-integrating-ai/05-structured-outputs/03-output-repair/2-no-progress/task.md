importance: 3

---

# Stop when nothing improves

The `triageWithRepair` loop in the article always uses all of its attempts. But sometimes the model returns the same problems twice in a row, for example when the ticket really contains an order ID in a format the schema doesn't allow. Another attempt is just money spent.

Change `triageWithRepair` so it gives up early, with a reason that says so, when an attempt has exactly the same problems as the attempt before it.
