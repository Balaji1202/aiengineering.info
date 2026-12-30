importance: 3

---

# Budget the evals

Larkspur's triage eval grows to 100 cases. A pilot run measured, per case and rep: about $0.036 for the pipeline and $0.007 for the judge.

The team merges about 40 PRs a month that touch prompts or tools, and each runs the eval with 3 reps. There's also a nightly run of the full set with 3 reps.

1. What do the evals cost per month?
2. The nightly run moves to the Message Batches API, at 50% of the price. What's the new monthly cost?
3. The PR runs switch to a calibrated `claude-haiku-5-5` judge, which costs $0.001 per case and rep. What's the total now?
4. Which other change from the article would you try next, and why?
