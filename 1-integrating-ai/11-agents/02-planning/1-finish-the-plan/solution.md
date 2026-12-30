Import `currentPlan` from `plan.ts`, add a flag next to `messages`:

```ts
let reminded = false;
```

and check the plan before returning:

```ts
if (response.stop_reason === "end_turn") {
  const open = currentPlan.filter((s) => s.status === "pending" || s.status === "in_progress");
  if (open.length > 0 && !reminded) {
    reminded = true;
    console.log(`  (reminder: ${open.length} unfinished steps)`);
    messages.push({
      role: "user",
      content:
        `Your plan still has unfinished steps: ${open.map((s) => `"${s.step}"`).join(", ")}. ` +
        "Finish them, or call update_plan to mark them skipped if they're not needed, then give your final answer.",
    });
    continue;
  }
  return response.content
    .filter((block) => block.type === "text")
    .map((block) => block.text)
    .join("");
}
```

The assistant's answer is already in `messages`, so the reminder follows it as a new user turn, and the loop goes on. A run where the model answered too early looks like this:

```
PLAN
  [>] Look up order A-10871
  [ ] Check the return policy
  [ ] Answer Sam
  get_order({"orderId":"A-10871"})
  (reminder: 3 unfinished steps)
PLAN
  [x] Look up order A-10871
  [>] Check the return policy
  [ ] Answer Sam
  search_policy({"query":"return"})
PLAN
  [x] Look up order A-10871
  [x] Check the return policy
  [x] Answer Sam
Your lamp has shipped; once it arrives you have 30 days to return it.
```

**Why only once?** The reminder is a nudge, not a hard rule. If the model ends its turn again, it has probably decided the remaining steps don't apply, and it may be right; plans made early are often wrong. Reminding forever could trap the agent in a loop, burning tokens until the turn limit. A check that *can* block completion should be precise and enforced in code, like the done criteria in [Stopping conditions](info:stopping-conditions).

Two traps to notice:

- A step like "Answer Sam" is, by nature, still pending when the model writes its answer. Tell the model in the `update_plan` description to mark all steps done or skipped before its final answer, or the reminder fires on almost every run.
- `currentPlan` is a module-level variable, shared by every run in the process. That's fine for a demo; a server handling many customers must keep a plan per task, for example in the task's database row.
