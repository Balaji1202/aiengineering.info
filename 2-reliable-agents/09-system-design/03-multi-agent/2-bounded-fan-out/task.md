importance: 4

---

# A bounded fan-out

A lead agent asks for 10 product reports at once. If you start 10 subagents together, you might hit the rate limit, and nothing stops the bill growing if each one runs long.

Write `fanOut(briefs, run, concurrency, tokenBudget)`:

- `run(brief)` runs one subagent and resolves to `{ answer, inputTokens, outputTokens }`.
- At most `concurrency` subagents run at the same time.
- Once the tokens used so far reach `tokenBudget`, start no new subagents. Ones already running may finish.
- Return the reports in the same order as the briefs (`null` for briefs that were skipped), the total tokens used, and how many were skipped.

Test it with a stub `run` that waits 100 ms and reports 5,000 input and 1,000 output tokens. Use 10 briefs, a concurrency of 3, and a budget of 40,000 tokens. How many tokens were used in the end, and why is it more than the budget?
