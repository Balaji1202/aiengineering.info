importance: 3

---

# A budget in dollars

Product managers don't think in tokens. They'd like each support task capped at **$0.50**.

Change `guarded-agent.ts` so the budget limit is in US dollars instead of tokens. Input and output tokens have different prices: for `claude-opus-5-6`, $4 per million input tokens and $20 per million output tokens at the time of writing (check the [pricing page](https://platform.claude.com/docs) for current prices).

Test it with a scripted model that reads a large policy document every turn: input tokens of 20,000 on the first turn, growing by 5,000 each turn, and 300 output tokens per turn. After which turn does the agent stop, and at what cost?
