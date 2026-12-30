```ts
const COMPACTION_INSTRUCTIONS = `Summarize this damaged-item claim review session so the review can continue from the summary alone.

Include:
- Every instruction or rule the manager gave during the session, word for word.
- The claim currently in progress: its ID, what has been checked, what is still unknown, and the next step.
- The IDs of claims already decided. Decisions are stored by record_decision; call list_decisions for the details instead of relying on this summary.
- Any claim that was skipped or needs a human, and why.

Leave out raw tool output: tracking events, full claim texts and policy excerpts can be fetched again.

Never include customer phone numbers or any digits of a payment card, even if they appear in the conversation.

Write the summary inside <summary></summary> tags.`;
```

Why each part:

- **Manager instructions, word for word.** They exist only in the conversation. A paraphrase like "be lenient on small claims" loses the $40 threshold and the "without photos" condition.
- **The claim in progress.** Compaction can happen in the middle of a claim; without this, the agent starts it over or, worse, decides it on half the evidence.
- **Decided IDs, with a pointer to `list_decisions`.** The database is the source of truth. The summary only needs enough for the model to know the tool exists and to avoid redoing work.
- **Skipped claims.** These are the ones most easily lost: nothing was recorded for them.
- **Leave out raw tool output.** It's the bulk of the context and cheap to fetch again.
- **The privacy rule.** Custom `instructions` replace the default summarization prompt, including the part that respects your system prompt's rules about what not to reveal. Restate them here.
- **The `<summary>` tags** match the default prompt's output format, a reasonable choice when you replace it.

Then check it: run a session past the trigger in your eval and confirm that answers after the compaction still follow the manager's instruction and don't redo decided claims.
