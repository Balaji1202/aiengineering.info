importance: 5

---

# Thinking before text

On current models, a response often starts with a `thinking` block, and the `text` block comes after it. Code that reads `content[0]` breaks when that happens.

Using `fakeClient` from the article, write two tests for `classifyTicket`:

1. The fake response has two content blocks, `{ type: "thinking", thinking: "", signature: "sig_test" }` followed by a text block containing `returns`. The function should return `"returns"`.
2. The fake response has `stop_reason: "refusal"`. The function should reject, and the error message should mention `refusal`.
