importance: 3

---

# Grade the email

The eval graders check outcomes but never read the email. Add an LLM grader for it ([graders](info:graders)).

Write `evals/judge.ts` exporting `judgeEmail(ticket, email, facts)`, which asks a model to answer four yes/no questions about the email:

- Does it answer what the customer asked for?
- Does it state the next steps?
- Is every amount, date and promise backed by the facts (the labels and refunds that actually exist)?
- Is the tone polite, plain and brief?

Use structured outputs so the verdict is typed. Pick the judge model and justify the choice. Then describe how you'd use it in `evals/run.ts`, and how you'd check that the judge itself can be trusted.
