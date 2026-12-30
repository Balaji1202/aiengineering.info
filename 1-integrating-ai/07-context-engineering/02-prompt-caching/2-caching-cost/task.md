importance: 3

---

# What caching saves

Larkspur's triage step sends 1,000 tickets a day. Each request has a 6,000-token shared prefix (instructions and handbook) and about 200 tokens of ticket. Tickets arrive every minute or so, so a 5-minute cache stays warm all day.

Write a short script that computes the daily *input* cost on `claude-opus-5-6` with and without caching. Use $4 per million input tokens, cache writes at 1.25× the input price and cache reads at 0.05×. (Prices change: in real code, take them from the pricing page.)
