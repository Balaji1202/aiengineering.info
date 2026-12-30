importance: 4

---

# Is a cheaper model good enough?

Larkspur gets about 10,000 tickets a month. Classification is a simple task, and the finance team asks whether a smaller model would do.

Extend the eval to run `promptV2` with both `claude-opus-5-6` and `claude-haiku-5-5`, and print each model's score and its cost for the 20 tickets and per 10,000 tickets. Use the token counts from each response's `usage`. Prices per million tokens, at the time of writing: Opus 5.6 $4 input / $20 output, Haiku 5.5 $0.10 / $0.50 ([check current prices](https://platform.claude.com/docs)).

How would you decide which model to use?
