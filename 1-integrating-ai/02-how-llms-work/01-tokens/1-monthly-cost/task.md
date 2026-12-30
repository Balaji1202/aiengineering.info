importance: 5

---

# What will triage cost per month?

Larkspur gets about 600 support tickets a day. A triage call reads about 2,500 input tokens (instructions, policy excerpt and the email) and writes about 400 output tokens.

Write `monthlyCost(model, perTicket, ticketsPerDay)` that returns the cost in USD for a 30-day month, and print it for `claude-opus-5-6`, `claude-sonnet-5-6` and `claude-haiku-5-5`. Use these list prices per million tokens (input / output): Opus 5.6 $4 / $20, Sonnet 5.6 $2 / $10, Haiku 5.5 $0.10 / $0.50.

What does the result tell you, and what does it *not* tell you about which model to use?
