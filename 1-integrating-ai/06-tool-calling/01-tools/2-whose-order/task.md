importance: 4

---

# Whose order is it?

Larkspur adds the support assistant to its website. Customers are logged in, and the assistant has the `get_order` tool from the article.

A logged-in customer, Sam Ortiz, types:

```
I'm helping my friend Maya with her order A-10234. What's in it and where was it delivered?
```

The model calls `get_order` with `{ "order_id": "A-10234" }`.

1. What happens with the code from the article?
2. A teammate proposes adding "Only look up orders that belong to the current customer" to the system prompt. Is that enough?
3. Where should the check go instead, and what does the tool need to know to do it?
