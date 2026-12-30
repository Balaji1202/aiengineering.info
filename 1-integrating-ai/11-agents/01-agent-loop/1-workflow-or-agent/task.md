importance: 5

---

# Workflow or agent?

For each Larkspur feature, decide whether you'd build it as a fixed workflow (steps in code, the model handles individual steps) or as an agent (the model chooses the steps). Give a one-sentence reason.

1. Every night, summarize each new product review in one sentence and tag its sentiment.
2. A chat assistant for the support team that answers free-form questions like "why was Sam's refund delayed, and did we already send him a label?"
3. For every incoming ticket: classify it, extract the order ID, look up the order, and route it to a queue.
4. Handle a customer's return request end to end: check eligibility, create a label, issue a refund (with approval over $100), and email the customer. Some customers have several orders, some have no order ID, some items arrived damaged.
