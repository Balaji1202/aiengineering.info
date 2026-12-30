importance: 4

---

# Run tools at the same time

When the model asks for `get_order` and `search_policy` in one response, the loop in the article runs them one after the other. In production, each might be a network call taking a few hundred milliseconds, and they don't depend on each other.

Change step 3 of the loop so all the tool calls from one response run concurrently. The results must still go back in one user message, each with the right `tool_use_id`, and one failing tool must not stop the others.
