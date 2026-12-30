```ts
import Anthropic from "@anthropic-ai/sdk";
import { createInterface } from "node:readline/promises";

const client = new Anthropic();
const rl = createInterface({ input: process.stdin, output: process.stdout });

const SYSTEM = `You are a support assistant for Larkspur Home, an online furniture store.
Keep answers to two or three sentences.`;

const messages: Anthropic.MessageParam[] = [];

while (true) {
  const line = (await rl.question("you> ")).trim();
  if (line === "" || line === "exit") break;

  messages.push({ role: "user", content: line });

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1000,
    system: SYSTEM,
    messages,
  });

  messages.push({ role: "assistant", content: response.content });

  const text = response.content
    .filter((block) => block.type === "text")
    .map((block) => block.text)
    .join("");
  console.log(`bot> ${text}`);
  console.log(`     (${response.usage.input_tokens} input tokens)`);
}

rl.close();
```

A typical session:

```
you> Hi, I'm Maya. My side table arrived with a cracked leg.
bot> I'm sorry to hear that, Maya! Damaged items get a free return label and a replacement or refund. Could you share your order number?
     (61 input tokens)
you> A-10234
bot> Thanks! I've noted order A-10234. Would you like a replacement or a refund?
     (112 input tokens)
you> exit
```

The input token count grows with every turn, because each request resends the whole conversation: the system prompt, every earlier question and every earlier answer. A long chat gets slower and more expensive per turn, even when the new question is short. [Keeping context small](info:small-context) covers what to do about it.

Note that the assistant turn is saved as `response.content`, not as the printed text, so no block is lost.
