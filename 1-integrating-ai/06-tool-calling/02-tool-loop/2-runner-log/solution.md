Don't `await` the runner; iterate over it. Each iteration yields one assistant message, before the runner executes that message's tools:

```ts
const runner = client.beta.messages.toolRunner({
  model: "claude-opus-5-6",
  max_tokens: 4000,
  max_iterations: 10,
  system: "You are a support assistant for Larkspur Home. Check the order and the policy before you answer.",
  tools: [getOrderTool, searchPolicyTool],
  messages: [{ role: "user", content: "My order A-10234 arrived with a cracked leg. Can I still return it?" }],
});

for await (const message of runner) {
  for (const block of message.content) {
    if (block.type === "tool_use") console.log(`-> ${block.name}(${JSON.stringify(block.input)})`);
    if (block.type === "text") console.log(block.text);
  }
  console.log(`[${message.stop_reason}] in=${message.usage.input_tokens} out=${message.usage.output_tokens}`);
}
```

A typical run:

```
-> get_order({"order_id":"A-10234"})
-> search_policy({"query":"return damaged item"})
[tool_use] in=1203 out=187
Yes. Your oak side table (order A-10234) was delivered on December 15, ...
[end_turn] in=1561 out=164
```

Notice that `in` grows from one request to the next: the second request carries the first response and both tool results. That growth is what [Context engineering](info:what-the-model-sees) is about.

The last message yielded is the final answer. As with the awaited form, check that its `stop_reason` is `end_turn`: the loop also ends when `max_iterations` is reached.
