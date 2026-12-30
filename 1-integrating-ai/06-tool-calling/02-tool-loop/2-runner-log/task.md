importance: 3

---

# Watch the tool runner work

`await client.beta.messages.toolRunner(...)` hides every intermediate step, which makes it hard to see what went wrong when an answer is bad.

Rewrite the tool runner example so it prints each tool call (name and input), any text, and, for every model response, its `stop_reason` and token usage. Hint: the runner can be used with `for await`.
