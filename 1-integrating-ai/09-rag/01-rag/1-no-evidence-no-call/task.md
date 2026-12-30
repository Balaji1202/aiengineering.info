importance: 5

---

# No evidence, no model call

A customer asks: "Do you price-match other stores?" Larkspur has no policy about price matching. Retrieval still returns three chunks, just not relevant ones, and the model has to work out that they don't answer the question.

Change `answer()` in `rag.ts` so that:

- chunks scoring below a minimum similarity `MIN_SCORE` are dropped,
- if no chunk is left, it returns a fixed fallback message *without calling the model*,
- otherwise it works as before.

How would you choose the value of `MIN_SCORE`?
