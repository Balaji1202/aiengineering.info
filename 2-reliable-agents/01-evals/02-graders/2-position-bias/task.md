importance: 3

---

# Detect position bias

A pairwise judge is a function `(a: string, b: string) => Promise<"A" | "B" | "tie">`. A fair judge's verdict depends on the replies, not on which one comes first.

Write `positionBiasCheck(judge, pairs)` that judges every pair twice, once in each order, and reports:

- how many pairs got a **consistent** verdict (the same reply won both times, or both were ties),
- how many **flipped** (the winner changed when the order changed),
- the share of decisive verdicts that went to position A.

To test your check without an API key, write two stand-in judges: a fair one that prefers the reply mentioning "30 days", and a biased one that agrees with it except that it calls every tie for A. Run both on four pairs of short replies.
