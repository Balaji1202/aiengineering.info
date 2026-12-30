Replace step 3 with:

```ts
// 3. Run every tool the model asked for, at the same time
const calls = response.content.filter((block) => block.type === "tool_use");
const results = await Promise.all(
  calls.map(async (call): Promise<Anthropic.ToolResultBlockParam> => {
    try {
      const output = await runTool(call.name, call.input);
      return { type: "tool_result", tool_use_id: call.id, content: output };
    } catch (error) {
      return {
        type: "tool_result",
        tool_use_id: call.id,
        content: error instanceof Error ? error.message : String(error),
        is_error: true,
      };
    }
  }),
);
```

Step 4 stays the same: `messages.push({ role: "user", content: results })`.

`Promise.all` keeps the results in the same order as `calls`, but order doesn't matter to the API anyway: each result carries its `tool_use_id`. What matters is that every call gets exactly one result.

The `try`/`catch` is *inside* the mapped function. That's what keeps one failure from affecting the rest: each promise always resolves, either to a normal result or to an `is_error` result. If you let an exception escape, `Promise.all` would reject as soon as the first tool failed and you'd lose the others' results. (`Promise.allSettled` is another way to get the same guarantee.)

Only run calls concurrently when they're independent and safe to run together. Two reads are fine. A tool that writes, such as `issue_refund`, deserves more care: see [Idempotency](info:idempotency).
