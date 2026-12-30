Add three variables next to the other counters:

```ts
const orderIds = task.match(/A-\d{5}/g) ?? [];
const lookedUp = new Set<string>();
let nudged = false;
```

Record lookups in the tool loop, just before running each tool:

```ts
if (block.name === "get_order") lookedUp.add((block.input as { orderId: string }).orderId);
```

And check in the `end_turn` case:

```ts
case "end_turn": {
  const missing = orderIds.filter((id) => !lookedUp.has(id));
  if (missing.length > 0) {
    if (nudged) {
      return { status: "stopped", reason: `answered without looking up ${missing.join(", ")}`, turns: turn, tokens };
    }
    nudged = true;
    messages.push({
      role: "user",
      content: `Before answering, look up ${missing.join(", ")} with get_order. Don't answer order questions from memory.`,
    });
    continue;
  }
  const answer = response.content
    .filter((block) => block.type === "text")
    .map((block) => block.text)
    .join("");
  return { status: "done", answer, turns: turn, tokens };
}
```

The tests:

```ts
const lazy = fakeClaude([
  { stop_reason: "end_turn", content: [{ type: "text", text: "Your order has probably shipped." }] },
  { stop_reason: "tool_use", content: [{ type: "tool_use", id: "t1", name: "get_order", input: { orderId: "A-10871" } }] },
  { stop_reason: "end_turn", content: [{ type: "text", text: "Your order A-10871 shipped and is on its way." }] },
]);
console.log(await runAgent(lazy, "Where is my order A-10871?"));

const stubborn = fakeClaude(() => ({ stop_reason: "end_turn", content: [{ type: "text", text: "It has probably shipped." }] }));
console.log(await runAgent(stubborn, "Where is my order A-10871?"));
```

```
{
  status: 'done',
  answer: 'Your order A-10871 shipped and is on its way.',
  turns: 3,
  tokens: 450
}
{
  status: 'stopped',
  reason: 'answered without looking up A-10871',
  turns: 2,
  tokens: 300
}
```

The guess ("probably shipped") never reaches the customer in either case.

This check is deliberately narrow: it tests one precise, cheap fact about the run. That's what makes it safe to enforce. A vague check, such as asking another model "is this answer complete?", is useful too, but it's a judgment that can be wrong, so it suits [evals](info:graders) better than a hard gate in the loop. Also note what this check can't catch: the agent could look up the order and still misreport its status. Catching that needs an eval that compares answers with the order data.
