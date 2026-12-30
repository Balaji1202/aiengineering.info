```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();
const MODEL = "claude-opus-5-6";

async function fitsBudget(system: string, document: string, budget: number): Promise<{ ok: boolean; tokens: number }> {
  const { input_tokens } = await client.messages.countTokens({
    model: MODEL,
    system,
    messages: [{ role: "user", content: document }],
  });
  return { ok: input_tokens <= budget, tokens: input_tokens };
}

const policy = "Returns are accepted within 30 days of delivery. ...";
const result = await fitsBudget("Answer questions using the policy below.", policy, 20_000);

if (!result.ok) {
  console.log(`Too big: ${result.tokens} tokens. Split it or retrieve only the relevant parts.`);
} else {
  console.log(`OK: ${result.tokens} tokens`);
}
```

Count the *whole* request, including the system prompt, not just the document: everything the model reads is input tokens. If you add tools later, pass them to `countTokens` as well.

The count uses the same model as the real call, because tokenizers differ between model families.

When a document doesn't fit, the answer is rarely "use a bigger budget". It's usually to send only the relevant parts, which is what [RAG](info:rag) does.
