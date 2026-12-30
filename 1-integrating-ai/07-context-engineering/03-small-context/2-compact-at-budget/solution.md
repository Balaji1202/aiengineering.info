```ts
import Anthropic from "@anthropic-ai/sdk";
import { compact, promptTokens } from "./context.ts";   // the functions from the article

const client = new Anthropic();
const BUDGET = 50_000;   // tokens; well below the window, chosen for cost and latency

let messages: Anthropic.MessageParam[] = [];

export async function chatTurn(userText: string): Promise<string> {
  messages.push({ role: "user", content: userText });

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 4000,
    system: "You are a support assistant for Larkspur Home.",
    messages,
  });
  messages.push({ role: "assistant", content: response.content });

  const size = promptTokens(response.usage);
  if (size > BUDGET) {
    console.log(`Context at ${size} tokens; compacting`);
    messages = await compact(messages);
  }

  return response.content
    .filter((block) => block.type === "text")
    .map((block) => block.text)
    .join("");
}
```

The check runs *after* a complete turn, when the last message is the assistant's reply. That's a safe moment to compact: nothing is waiting for a tool result, and the customer has their answer.

`promptTokens` adds the cache fields to `input_tokens`. Checking `response.usage.input_tokens` alone would usually show a small number once caching is on, and the budget would never trigger.

After compaction, `messages` holds a single user message with the summary. The next `chatTurn` appends the new user message right after it. Two user messages in a row are allowed; the API combines them into one turn.

The budget is a product decision, not a technical limit. 50,000 tokens is far below the context window; you'd choose it because every request in a long chat costs more and responds more slowly than the one before. Log how often compaction happens and whether answers after it get worse. That's a question for an [eval](info:first-eval).
