```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const email = "I was charged twice for order A-10871. Please refund the extra charge.";

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1000,
  messages: [{
    role: "user",
    content: `Classify this support email into exactly one category: shipping, returns, billing or other.
Reply with the category name only, in lowercase.

Email:
${email}`,
  }],
});

if (response.stop_reason !== "end_turn") {
  throw new Error(`Unexpected stop_reason: ${response.stop_reason}`);
}

const text = response.content
  .filter((block) => block.type === "text")
  .map((block) => block.text)
  .join("")
  .trim();

console.log(text);   // billing
```

The prompt lists the allowed answers and asks for the name only, so the reply is easy to use in code.

Checking `stop_reason` first means a cut-off or refused answer raises an error instead of printing something half-finished.

This still trusts the model to follow the format. A reply like `Billing.` would slip through. [Structured outputs](info:json-output) shows how to guarantee the shape of the answer.
