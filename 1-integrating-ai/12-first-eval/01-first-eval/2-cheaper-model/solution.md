Give the classifier a `model` parameter and a place to add up token usage. `classify-model.ts`:

```ts
import Anthropic from "@anthropic-ai/sdk";
import { zodOutputFormat } from "@anthropic-ai/sdk/helpers/zod";
import * as z from "zod";
import type { Category } from "./dataset.ts";

const client = new Anthropic();

const Result = z.object({
  category: z.enum(["shipping", "returns", "billing", "other"]),
});

export type Usage = { inputTokens: number; outputTokens: number };

export async function classifyWith(model: string, prompt: string, ticket: string, usage: Usage): Promise<Category> {
  const response = await client.messages.parse({
    model,
    max_tokens: 1000,
    system: prompt,
    messages: [{ role: "user", content: `<ticket>\n${ticket}\n</ticket>` }],
    output_config: { format: zodOutputFormat(Result) },
  });
  usage.inputTokens += response.usage.input_tokens;
  usage.outputTokens += response.usage.output_tokens;
  if (response.stop_reason !== "end_turn" || !response.parsed_output) {
    throw new Error(`No usable output: ${response.stop_reason}`);
  }
  return response.parsed_output.category;
}
```

`eval-models.ts`:

```ts
import { examples } from "./dataset.ts";
import { promptV2 } from "./classify.ts";
import { classifyWith, type Usage } from "./classify-model.ts";
import { runEval, report } from "./run-eval.ts";

// USD per million tokens (input, output). Prices change: check the pricing page.
const models = [
  { id: "claude-opus-5-6", input: 4, output: 20 },
  { id: "claude-haiku-5-5", input: 0.1, output: 0.5 },
];

for (const model of models) {
  const usage: Usage = { inputTokens: 0, outputTokens: 0 };
  const results = await runEval(examples, (ticket) => classifyWith(model.id, promptV2, ticket, usage));
  report(model.id, results);
  const usd = (usage.inputTokens * model.input + usage.outputTokens * model.output) / 1_000_000;
  console.log(`  cost for ${examples.length} tickets: $${usd.toFixed(4)}, per 10,000 tickets: $${((usd / examples.length) * 10_000).toFixed(2)}`);
}
```

Run it and you get a score and a cost for each model. We won't print numbers here: they depend on the models' current versions and prices, which is exactly why you measure instead of looking them up.

**How to decide.** Start from what a mistake costs the business. A misrouted ticket here costs a few minutes of an agent's time. Then:

- If the smaller model's score is as good as the larger one's, within the noise you measured by running twice, use the smaller model. At these prices, it costs a small fraction as much per ticket.
- If it's worse, look at *which* cases it fails (the confusion matrix from the previous task). Failing only on ambiguous cases may be acceptable; failing on obvious ones isn't.
- With 20 examples you can only see large differences. Before switching a production system, grow the dataset, ideally from real tickets.

Notice that the eval made this a measurement instead of a debate. Without it, "Haiku is probably fine for classification" and "we should use the best model" are both opinions. [Choosing a model](info:choosing-a-model) covers the trade-offs in more detail.
