importance: 3

---

# Will it fit?

Before sending a long document to the model, Larkspur wants to check that the request stays under a token budget of its own choosing (smaller than the model's limit, to control cost).

Write `fitsBudget(system, document, budget)` that counts the input tokens of a request with that system prompt and the document as the user message, and returns `{ ok, tokens }`. Use it to print either `OK: N tokens` or a message saying the document is too big.
