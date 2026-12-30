importance: 4

---

# Test the decisions

The workflow version of returns in the article mixes the model call and the decisions in `handleReturn`, so you can't test the decisions without calling the model.

Split it: move the decisions into a pure function `decide(req: ReturnRequest): Outcome` in `decide.ts`, add a rule that asks the customer when no items are named, and write tests with `node:test` for at least five cases. Run them with `node --test`.
