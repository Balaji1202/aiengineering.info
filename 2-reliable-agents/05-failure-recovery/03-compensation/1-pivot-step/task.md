importance: 4

---

# Past the pivot

Extend `runSaga` from the article so a step can be marked as the pivot:

```ts
{ name: "issue_refund", run: ..., pivot: true }
```

Once the pivot step succeeds, the saga only moves forward:

- a later step that fails is retried up to 3 times with a growing delay;
- if it still fails, the saga returns `needs_human` **without** running any compensations.

Before the pivot, the saga behaves as before.

Test it with steps where the email service fails twice and then works. The result should be `completed`, with 3 email attempts.
