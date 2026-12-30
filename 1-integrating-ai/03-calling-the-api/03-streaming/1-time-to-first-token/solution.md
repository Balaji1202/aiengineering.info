```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const start = performance.now();
let firstTokenAt: number | undefined;

const stream = client.messages.stream({
  model: "claude-opus-5-6",
  max_tokens: 2000,
  messages: [{ role: "user", content: "Write a 150-word apology to a customer whose sofa was delivered two weeks late." }],
});

stream.on("text", (delta) => {
  firstTokenAt ??= performance.now();
  process.stdout.write(delta);
});

const message = await stream.finalMessage();
const end = performance.now();

console.log("\n");
console.log(`time to first token: ${Math.round(firstTokenAt! - start)} ms`);
console.log(`total time:          ${Math.round(end - start)} ms`);
console.log(`output tokens:       ${message.usage.output_tokens}`);
```

A typical result (your numbers will differ):

```
...We truly appreciate your patience.

time to first token: 2140 ms
total time:          5630 ms
output tokens:       231
```

`firstTokenAt ??= performance.now()` records the time only for the first delta.

Time to first token includes the time the model spends thinking before it writes any text (see [Thinking and effort](info:thinking-and-effort)), so it varies with how hard the model decides the request is. Total time grows with the length of the answer. Streaming improves the first number; only a shorter answer, a faster model or less thinking improves the second.

These are the two numbers you'll track in production; [Cost and latency tracking](info:cost-latency-tracking) builds dashboards on them.
