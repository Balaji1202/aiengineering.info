# Embeddings

A customer writes: "My lamp arrived broken. Can I send it back?" Larkspur's policy page never uses the word "broken". It says "damaged or defective". A keyword search for "broken" finds nothing, yet any person would point to that policy right away.

To find text by *meaning* instead of by exact words, we turn text into numbers that capture meaning. Those numbers are called **embeddings**. They power semantic search, [retrieval-augmented generation](info:rag), deduplication, and clustering. In this article we see what an embedding is, how to compare two of them, and how to get real ones from an embeddings API.

## Text as a point in space

An **embedding** is a list of numbers, a vector, that an embedding model computes from a piece of text. Texts with similar meaning get vectors that point in similar directions.

Real models produce vectors with hundreds or thousands of numbers, and no single number has a meaning you can name. To build intuition, imagine a model with only three dimensions: "about refunds", "about shipping" and "about damage".

```ts
const refundQuestion = [0.9, 0.1, 0.2];   // "When do I get my money back?"
const refundPolicy   = [0.8, 0.2, 0.1];   // "Refunds reach your account in 5-10 business days."
const shippingPolicy = [0.1, 0.9, 0.3];   // "Orders ship in 3-7 business days."
```

The question and the refund policy point almost the same way. The shipping policy points somewhere else. We need a number that says how close two directions are.

## Cosine similarity

**Cosine similarity** is the cosine of the angle between two vectors. It's 1 when they point the same way, 0 when they're unrelated (at right angles), and negative when they point in opposite directions.

The formula is the dot product divided by the lengths of both vectors. In TypeScript, `similarity.ts`:

```ts
export function dot(a: number[], b: number[]): number {
  let sum = 0;
  for (let i = 0; i < a.length; i++) sum += a[i] * b[i];
  return sum;
}

export function cosine(a: number[], b: number[]): number {
  if (a.length !== b.length) throw new Error(`Dimension mismatch: ${a.length} vs ${b.length}`);
  const lengths = Math.sqrt(dot(a, a)) * Math.sqrt(dot(b, b));
  return lengths === 0 ? 0 : dot(a, b) / lengths;
}
```

The `lengths === 0` check handles an all-zero vector, which has no direction. Real embedding models don't return one, but the toy model below can.

```ts
import { cosine } from "./similarity.ts";

console.log(cosine(refundQuestion, refundPolicy).toFixed(3));     // 0.987
console.log(cosine(refundQuestion, shippingPolicy).toFixed(3));   // 0.271
```

Cosine similarity ignores the *length* of the vectors and only compares direction. That's what we want: a long policy and a short question can still be about the same thing.

```smart header="Dot product and normalized vectors"
Many embedding APIs, Voyage AI's included, return vectors with length 1. For those, the lengths in the formula are both 1, so cosine similarity equals the plain dot product, which is cheaper to compute. Check your provider's docs before you rely on it.
```

## A toy embedding model

To run examples without an API key, we'll use a toy stand-in for a real model. It has eight hand-picked "meanings", and a few words point to each one. Save it as `toy-embed.ts`:

```ts
// A toy stand-in for an embedding model, so examples run without an API key.
// Each dimension is one "meaning"; a few hand-picked words point to it.
const concepts: Record<string, string[]> = {
  return:   ["return", "returns", "returned", "exchange", "exchanged", "send"],
  damage:   ["damaged", "damage", "broken", "cracked", "defective", "scratched"],
  refund:   ["refund", "refunds", "refunded", "money", "payment", "charged"],
  time:     ["days", "weeks", "long", "when", "soon"],
  shipping: ["ship", "ships", "shipping", "delivery", "arrive", "arrives", "arrived", "tracking"],
  sale:     ["final", "sale", "clearance"],
  care:     ["clean", "cloth", "wipe", "cleaners", "polish"],
  wood:     ["wood", "oak", "walnut", "furniture"],
};
const dims = Object.keys(concepts);

export function toyEmbed(text: string): number[] {
  const words = text.toLowerCase().match(/[a-z]+/g) ?? [];
  const vector = dims.map((dim) => words.filter((w) => concepts[dim].includes(w)).length);
  const length = Math.hypot(...vector);
  return length === 0 ? vector : vector.map((x) => x / length);   // unit length
}

export const toyDimensions = dims;
```

A real model learns its dimensions from enormous amounts of text, so it knows that "broken" and "damaged" are related without anyone writing a list. The toy has the same *shape* (text in, fixed-length vector out), which is all our search code needs.

We also need something to search. Here is Larkspur's policy corpus, `policies.ts`, which we'll reuse in the next articles:

```ts
export type PolicyDoc = { id: string; title: string; text: string };

export const policies: PolicyDoc[] = [
  { id: "returns-window", title: "Return window",
    text: "You can return most items within 30 days of delivery. Items must be unused and in their original packaging. Start a return from your order page." },
  { id: "damaged-items", title: "Damaged or defective items",
    text: "If an item arrives damaged or defective, contact us within 30 days of delivery. We email you a free return label, and you choose a replacement or a full refund. Photos of the damage help us process the claim faster." },
  { id: "final-sale", title: "Final sale items",
    text: "Items marked final sale can't be returned or exchanged. The final sale label is shown on the product page and on your receipt." },
  { id: "refunds", title: "Refunds",
    text: "Refunds go to your original payment method. Once we receive your return, the refund reaches your account in 5-10 business days. Refunds over $100 are reviewed by a manager before they're issued." },
  { id: "shipping", title: "Shipping times",
    text: "Orders within the US ship in 3-7 business days. You get a tracking link by email as soon as your order ships." },
  { id: "wood-care", title: "Caring for wood furniture",
    text: "Wipe wood furniture with a soft, dry cloth. Avoid harsh cleaners and keep it out of direct sunlight to prevent fading." },
  { id: "gift-cards", title: "Gift cards",
    text: "Larkspur gift cards never expire and can't be redeemed for cash. Items paid for with a gift card are refunded as store credit." },
];
```

Now compare the customer's question with every policy:

```ts
import { toyEmbed } from "./toy-embed.ts";
import { cosine } from "./similarity.ts";
import { policies } from "./policies.ts";

const q = toyEmbed("My lamp arrived broken. Can I send it back?");

for (const doc of policies) {
  console.log(cosine(q, toyEmbed(doc.text)).toFixed(3), doc.id);
}
```

```
0.707 returns-window
0.866 damaged-items
0.258 final-sale
0.136 refunds
0.480 shipping
0.000 wood-care
0.000 gift-cards
```

The damaged-items policy scores highest, even though it shares no word with "broken". That's the whole point of embeddings.

## Real embeddings from an API

Anthropic doesn't offer an embedding model, so you use a separate embeddings provider. Anthropic's [embeddings guide](https://platform.claude.com/docs/en/build-with-claude/embeddings) uses Voyage AI (now part of MongoDB), and so will we. Other providers (OpenAI, Google, Cohere, open-source models you host yourself) work the same way: send text, get vectors back.

Voyage has a plain REST API, so we don't need an SDK, just `fetch`. Create a model API key (the guide above shows where; new keys are created in MongoDB Atlas) and put it in the `VOYAGE_API_KEY` environment variable, just like `ANTHROPIC_API_KEY` in [Project setup](info:setup). Then create `voyage.ts`:

```ts
// Keys created in MongoDB Atlas use ai.mongodb.com; older Voyage platform keys use api.voyageai.com.
const VOYAGE_URL = "https://ai.mongodb.com/v1/embeddings";
const MODEL = "voyage-4";

type InputType = "query" | "document";

type EmbeddingResponse = {
  data: { embedding: number[]; index: number }[];
  model: string;
  usage: { total_tokens: number };
};

export async function embed(texts: string[], inputType: InputType): Promise<number[][]> {
  const response = await fetch(VOYAGE_URL, {
    method: "POST",
    headers: {
      "content-type": "application/json",
      authorization: `Bearer ${process.env.VOYAGE_API_KEY}`,
    },
    body: JSON.stringify({ input: texts, model: MODEL, input_type: inputType }),
  });
  if (!response.ok) {
    throw new Error(`Voyage API error ${response.status}: ${await response.text()}`);
  }
  const body = (await response.json()) as EmbeddingResponse;
  return body.data
    .sort((a, b) => a.index - b.index)
    .map((item) => item.embedding);
}
```

A few things to notice:

- **Batching.** `input` takes an array, so you embed many texts in one request. One request per text is slow and wastes your rate limit. Voyage caps a request at 1,000 texts and a total token count that depends on the model.
- **`input_type`.** Set it to `"document"` for the texts you store and `"query"` for the user's question. Voyage adds a short instruction in front of each text, which tends to improve retrieval. Use the same model for both sides.
- **`index`.** Each result says which input it belongs to. Sorting by it keeps vectors lined up with your texts.
- **Usage.** `usage.total_tokens` is what you pay for, just as with the Messages API.

Use it the same way as the toy:

```ts
import { embed } from "./voyage.ts";
import { cosine } from "./similarity.ts";
import { policies } from "./policies.ts";

const docVectors = await embed(policies.map((p) => p.text), "document");
const [queryVector] = await embed(["My lamp arrived broken. Can I send it back?"], "query");

console.log(docVectors.length, docVectors[0].length);   // 7 1024
for (let i = 0; i < policies.length; i++) {
  console.log(cosine(queryVector, docVectors[i]).toFixed(3), policies[i].id);
}
```

`voyage-4` returns 1,024 numbers per text by default. Expect the damaged-items policy at the top, but the scores themselves will look different from the toy's: real models rarely give 0 or 1, and the range of "good" scores differs from model to model.

```warn header="Check the provider's docs"
Model names, endpoints, default dimensions and request limits change. Before you build on them, check Anthropic's [embeddings guide](https://platform.claude.com/docs/en/build-with-claude/embeddings) and the [Embedding and Reranking API reference](https://www.mongodb.com/docs/api/doc/atlas-embedding-and-reranking-api/). This article was checked against them in December 2026. Voyage also has an official TypeScript client (the `voyageai` npm package) if you prefer an SDK to `fetch`.
```

```warn header="Vectors from different models don't mix"
Every model has its own space. A vector from `voyage-4` compared with one from another model (or another output dimension) gives a meaningless number, and nothing will warn you. Store the model name with each vector, and when you switch models, re-embed everything.
```

## What embeddings are good and bad at

Embeddings capture what a text is *about*. They're good at:

- Synonyms and paraphrases: "broken" finds "damaged", "money back" finds "refund".
- Different wording between questions and documents, which is the usual case in support.
- Many languages, with multilingual models.

They're weak at:

- **Exact identifiers.** Order numbers, SKUs and error codes like `A-10234` carry little meaning, so their vectors are close to many other texts. Keyword search does better; [hybrid search](info:retrieval-reranking) combines both.
- **Negation and small details.** "Items that *can* be returned" and "items that *can't* be returned" are about the same topic, so their embeddings are close.
- **Numbers and logic.** "Refunds over $100" and "refunds under $100" look alike to an embedding.
- **Long texts.** One vector for a 20-page document averages everything together. That's why we [split documents into chunks](info:chunking).

Similarity says "these texts are about the same thing", not "this text answers the question". Keep that in mind when we build retrieval on top of it.

## Summary

- An embedding is a vector that represents a text's meaning; similar texts get vectors pointing in similar directions.
- Cosine similarity compares directions: close to 1 means similar. For unit-length vectors it equals the dot product.
- Claude has no embeddings endpoint; use an embeddings provider such as Voyage AI, through its REST API.
- Embed in batches, use `input_type: "document"` for stored texts and `"query"` for questions, and never compare vectors from different models.
- Embeddings are good at meaning and paraphrase, weak at exact IDs, negation, numbers and long texts.
