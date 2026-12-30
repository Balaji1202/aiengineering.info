importance: 4

---

# A bounded refinement loop

Turn the evaluator-optimizer example into a reusable function:

```ts
refine(draft, review, revise, maxRevisions = 2): Promise<{ text: string; revisions: number; passed: boolean }>
```

`draft`, `review` and `revise` are functions you pass in, so you can test the loop with stubs instead of a model. `review` returns `{ pass: true }` or `{ pass: false, feedback }`. The result must say whether the final text passed, so the caller can send failures to a person.

Test it with a stub reviewer that requires a label ID and refund timing in the reply, and with a reviewer that never passes.
