`decide.ts`:

```ts
export type ReturnRequest = {
  order_id: string | null;
  skus_or_item_names: string[];
  reason: "damaged" | "defective" | "changed_mind" | "unclear";
  wants: "refund" | "replacement" | "unclear";
};
export type Outcome = { action: "ask_customer" | "escalate" | "label_and_refund" | "label_and_replace"; note: string };

// Pure: no model, no I/O. The model's job ends when ReturnRequest exists.
export function decide(req: ReturnRequest): Outcome {
  if (!req.order_id) return { action: "ask_customer", note: "Which order is this about?" };
  if (req.skus_or_item_names.length === 0) return { action: "ask_customer", note: "Which items would you like to return?" };
  if (req.reason === "unclear" || req.wants === "unclear") return { action: "escalate", note: "Unclear request" };
  return req.wants === "refund"
    ? { action: "label_and_refund", note: `Refund ${req.skus_or_item_names.join(", ")}` }
    : { action: "label_and_replace", note: `Replace ${req.skus_or_item_names.join(", ")}` };
}
```

`decide.test.ts`:

```ts
import assert from "node:assert/strict";
import { test } from "node:test";
import { decide, type ReturnRequest } from "./decide.ts";

const base: ReturnRequest = { order_id: "A-10234", skus_or_item_names: ["LMP-220"], reason: "damaged", wants: "refund" };

test("damaged item, refund wanted", () => {
  assert.equal(decide(base).action, "label_and_refund");
});
test("replacement wanted", () => {
  assert.equal(decide({ ...base, wants: "replacement" }).action, "label_and_replace");
});
test("no order ID: ask", () => {
  assert.equal(decide({ ...base, order_id: null }).action, "ask_customer");
});
test("no items: ask", () => {
  assert.equal(decide({ ...base, skus_or_item_names: [] }).action, "ask_customer");
});
test("unclear wish: escalate", () => {
  assert.equal(decide({ ...base, wants: "unclear" }).action, "escalate");
});
```

```bash
node --test decide.test.ts
```

```
✔ damaged item, refund wanted
✔ replacement wanted
✔ no order ID: ask
✔ no items: ask
✔ unclear wish: escalate
ℹ tests 5
ℹ pass 5
ℹ fail 0
```

`handleReturn` shrinks to one line: `return decide(await extract(email));`.

This is the practical advantage of a workflow. Every rule is ordinary code with ordinary tests that run in milliseconds and cost nothing. The model's part shrinks to one question, "did `extract` produce the right fields?", which you measure with an eval over real emails ([Your first eval](info:first-eval)). An agent's decisions can only be tested through the model, by running it many times ([Regression testing](info:regression-testing)).
