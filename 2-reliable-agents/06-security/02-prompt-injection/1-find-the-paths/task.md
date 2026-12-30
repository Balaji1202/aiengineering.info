importance: 5

---

# Find the injection paths

Larkspur wants a "product expert" chat agent on its website. The design:

- It answers questions about products, using a `search_products` tool that returns product descriptions **and customer reviews**.
- For signed-in customers, it can call `get_order_history()` to give personal recommendations.
- It can call `fetch_url(url)` to read manufacturer spec sheets linked from product pages.
- Its replies are rendered as Markdown in the chat window, so it can show product images.

1. List every place where untrusted text enters this agent's context.
2. Describe one concrete attack that steals a signed-in customer's order history.
3. Propose design changes that block it, without relying on the model noticing the attack.
