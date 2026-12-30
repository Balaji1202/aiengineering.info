```ts
import Anthropic from "@anthropic-ai/sdk";
import { policies } from "./policies.ts";
import { embed } from "./voyage.ts";
import { search, type Chunk } from "./search.ts";
import { SYSTEM, buildPrompt } from "./rag-prompt.ts";

const client = new Anthropic();
const MIN_SCORE = 0.5;   // tune on your own data and embedding model

const FALLBACK = "I couldn't find a policy that answers this. I've passed your question to our support team.";

const vectors = await embed(policies.map((p) => p.text), "document");
const index: Chunk[] = policies.map((p, i) => ({ id: p.id, text: p.text, vector: vectors[i] }));

async function answer(question: string): Promise<string> {
  const [queryVector] = await embed([question], "query");
  const hits = search(queryVector, index, 3).filter((hit) => hit.score >= MIN_SCORE);
  if (hits.length === 0) {
    return FALLBACK;   // no model call: nothing to ground the answer in
  }
  const docs = hits.map((hit) => policies.find((p) => p.id === hit.chunk.id)!);

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1000,
    system: SYSTEM,
    messages: [{ role: "user", content: buildPrompt(question, docs) }],
  });
  if (response.stop_reason !== "end_turn") {
    throw new Error(`Unexpected stop_reason: ${response.stop_reason}`);
  }
  return response.content
    .filter((block) => block.type === "text")
    .map((block) => block.text)
    .join("");
}

console.log(await answer("Do you price-match other stores?"));
```

The check saves a model call and removes a chance for the model to improvise. It also gives you a clear signal to count: how often customers ask things your documents don't cover. That's a list of policies to write.

`0.5` is only a placeholder. Similarity scores aren't probabilities, and their range depends on the embedding model: one model's "clearly relevant" may be 0.8, another's 0.5. To choose a value, collect a few dozen real questions, half answerable from your documents and half not, print the best score for each, and pick a threshold that separates the two groups. If they overlap a lot, keep the threshold low and rely on the "say you don't know" instruction for the uncertain middle. Re-check the threshold whenever you change the embedding model.
