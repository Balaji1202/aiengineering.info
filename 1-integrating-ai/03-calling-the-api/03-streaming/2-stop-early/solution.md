```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const LIMIT = 300;
let received = "";

const stream = client.messages.stream({
  model: "claude-opus-5-6",
  max_tokens: 4000,
  messages: [{ role: "user", content: "Write a detailed product description for a solid oak dining table that seats six." }],
});

stream.on("text", (delta) => {
  received += delta;
  process.stdout.write(delta);
  if (received.length >= LIMIT) {
    stream.abort();
  }
});

try {
  const message = await stream.finalMessage();
  console.log(`\n[complete: ${message.stop_reason}]`);
} catch (err) {
  if (err instanceof Anthropic.APIUserAbortError) {
    console.log(`\n[preview stopped after ${received.length} characters]`);
  } else {
    throw err;
  }
}
```

A typical result:

```
Gather around the Larkspur solid oak dining table, crafted from sustainably sourced
white oak with a hand-rubbed natural finish. Its generous 72-inch top seats six in
comfort, and the gently tapered legs give it a light, timeless look that fits both
modern and farmhouse
[preview stopped after 302 characters]
```

`stream.abort()` closes the HTTP connection, so the model stops generating and you stop paying for further output. After an abort, `finalMessage()` rejects with `Anthropic.APIUserAbortError`, which we catch and treat as a normal outcome. Any other error is rethrown.

The count is a little over 300 because a delta can hold several characters. The same pattern is what the browser example in the article does when the user closes the page.
