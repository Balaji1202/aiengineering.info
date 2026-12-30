importance: 4

---

# Detect tampering

The article's audit log stores, in each row, the hash of the previous row. Write `verifyChain()` that walks the whole log in order and returns `{ ok: true }` if every row is intact, or `{ ok: false, brokenAt: id }` with the ID of the first row where the chain breaks.

Test it by recording three events, then:

1. changing the `details` of row 2 with an `UPDATE`, and
2. deleting row 2 instead.

Both changes should be detected.
