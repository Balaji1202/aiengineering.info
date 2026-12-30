```ts
import Anthropic from "@anthropic-ai/sdk";
import { readFileSync, readdirSync } from "node:fs";
import { join } from "node:path";

const client = new Anthropic();
const BUDGET = 50_000;   // tokens you're willing to send with every question

const dir = join(import.meta.dirname, "docs");
const corpus = readdirSync(dir)
  .filter((name) => name.endsWith(".md"))
  .map((name) => `<document name="${name}">\n${readFileSync(join(dir, name), "utf8")}\n</document>`)
  .join("\n");

const { input_tokens } = await client.messages.countTokens({
  model: "claude-opus-5-6",
  messages: [{ role: "user", content: corpus }],
});

console.log(`Corpus: ${input_tokens} tokens`);
console.log(input_tokens <= BUDGET ? "Put it all in the prompt and cache it." : "Use retrieval.");
```

`import.meta.dirname` is the folder of the script itself, so the script finds `docs/` no matter which directory you run it from.

Rules of thumb like "four characters per token" are rough averages for English prose. Tables, code, product codes and non-English text can take many more tokens per character ([Tokens](info:tokens)), and token counts differ between models. The API counts exactly what the model you'll call would see, and the token-counting endpoint is free to call.

The budget itself is a business decision, not a technical one: multiply the token count by the cached input price and your expected number of questions per day, and compare that with the cost of building and running a retrieval pipeline. Re-run the script when the corpus grows.
