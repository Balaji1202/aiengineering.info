Add three counters at the top of `runAgent`:

```ts
let inputTokens = 0;
let outputTokens = 0;
let toolCalls = 0;
```

After each response:

```ts
messages.push({ role: "assistant", content: response.content });
inputTokens += response.usage.input_tokens;
outputTokens += response.usage.output_tokens;
console.log(`[turn ${turn}] ${response.stop_reason}, ${response.usage.input_tokens} in / ${response.usage.output_tokens} out`);

if (response.stop_reason === "end_turn") {
  console.log(`Done in ${turn} turns, ${toolCalls} tool calls, ${inputTokens} input + ${outputTokens} output tokens`);
  return response.content
    .filter((block) => block.type === "text")
    .map((block) => block.text)
    .join("");
}
```

And in the tool loop, count each call:

```ts
toolCalls++;
console.log(`  ${block.name}(${JSON.stringify(block.input)})`);
```

The output looks like this (the numbers are illustrative; yours will differ):

```
[turn 1] tool_use, 812 in / 64 out
  get_order({"orderId":"A-10234"})
[turn 2] tool_use, 1003 in / 98 out
  days_since({"date":"2026-12-09"})
  search_policy({"query":"return"})
[turn 3] end_turn, 1187 in / 121 out
Done in 3 turns, 3 tool calls, 3002 input + 283 output tokens
```

**Input tokens grow every turn.** The API is [stateless](info:context-window): each request resends the system prompt, the tool definitions and the whole conversation so far, including every earlier tool result. So the total input cost of a run grows roughly with the *square* of the number of turns. An agent that takes 30 turns costs far more than ten times one that takes 3.

That's why agents need [stopping conditions](info:stopping-conditions), why big tool results hurt ([Keeping context small](info:small-context)), and why [prompt caching](info:prompt-caching) matters so much for agents: the repeated prefix can be read from cache at a fraction of the price.
