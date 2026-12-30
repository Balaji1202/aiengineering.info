```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

for await (const model of client.models.list()) {
  const window = model.max_input_tokens?.toLocaleString("en-US") ?? "?";
  const output = model.max_tokens?.toLocaleString("en-US") ?? "?";
  console.log(`${model.id.padEnd(22)} context ${window.padStart(9)}  max output ${output.padStart(7)}`);
}
```

A typical result (your list depends on your account and on when you run it):

```
claude-opus-5-6        context 1,000,000  max output 128,000
claude-sonnet-5-6      context 1,000,000  max output 128,000
claude-haiku-5-5       context 1,000,000  max output 128,000
...
```

`client.models.list()` returns a paginated list. `for await` iterates over it and fetches the next page automatically when needed, so you don't deal with page tokens yourself. The same pattern works for other list endpoints in the SDK.

`max_input_tokens?.toLocaleString(...) ?? "?"` handles a `null` value: `?.` skips the call, and `??` supplies the fallback.

The list is the honest answer to "which models can I use?": it reflects your account today, including models that have been added since this course was written and without the ones that have been retired.
