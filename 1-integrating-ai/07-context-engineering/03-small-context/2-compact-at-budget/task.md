importance: 4

---

# Compact at a budget

Write `chatTurn(userText)` for a simple Larkspur chat (no tools). It keeps the conversation in a module-level `messages` array, sends it, appends the reply and returns the reply's text.

After each reply, check the full prompt size. When it passes a budget of 50,000 tokens, replace the history with a compacted one, using `compact()` and `promptTokens()` from the article.
