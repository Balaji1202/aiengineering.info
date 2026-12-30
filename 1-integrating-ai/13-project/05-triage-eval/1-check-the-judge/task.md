importance: 5

---

# Check the judge

Before trusting the reply judge, prove it fails replies you know are bad.

Write `eval/judge-check.ts` that takes case E06 (Lucas wants to return a final sale lamp) and asks `judgeReply` to grade four bad drafts:

- an empty reply,
- "I don't know.",
- a reply meant for a different customer,
- a reply that ignores the final sale rule and promises a return label and refund.

Each must fail at least one criterion. Print which criteria failed for each draft, and exit with a non-zero code if any bad draft passes.
