# Project: look up orders and draft replies

In [the previous step](info:triage-build) we set up the project and built the classifier. Now the second and third steps of the pipeline: retrieve the policy that applies, and draft a reply. The drafter needs facts the email doesn't contain, so first we give it two tools to look up the customer's orders.

## Order tools

`src/orders.ts` defines two read-only tools and runs them:

```ts
import { readFileSync } from "node:fs";
import type Anthropic from "@anthropic-ai/sdk";
import type { Order } from "./types.ts";

// Stand-in for the order database: a JSON file loaded once.
const ORDERS: Order[] = JSON.parse(
  readFileSync(`${import.meta.dirname}/../data/orders.json`, "utf8"),
);

export const orderToolDefinitions: Anthropic.Tool[] = [
  {
    name: "get_order",
    description:
      "Look up one order by its ID (format A-12345). Returns items, total in USD, status, " +
      "order date and delivery date. Only finds orders that belong to the customer who sent the email.",
    strict: true,
    input_schema: {
      type: "object",
      properties: { order_id: { type: "string", description: "Order ID, for example A-10234" } },
      required: ["order_id"],
      additionalProperties: false,
    },
  },
  {
    name: "list_customer_orders",
    description:
      "List the recent orders of the customer who sent the email. Use it when the email " +
      "doesn't mention an order ID.",
    strict: true,
    input_schema: { type: "object", properties: {}, additionalProperties: false },
  },
];

export type ToolOutcome = { content: string; isError: boolean; orders: Order[] };

// The tools only ever see the sender's own orders: the model can't look up
// someone else's order, whatever the email asks for.
export function runOrderTool(customerEmail: string, name: string, input: unknown): ToolOutcome {
  const mine = ORDERS.filter((o) => o.customerEmail === customerEmail.toLowerCase());

  if (name === "get_order") {
    const id = String((input as { order_id?: unknown }).order_id ?? "").trim().toUpperCase();
    const order = mine.find((o) => o.id === id);
    if (!order) {
      return {
        content: `No order ${id} for ${customerEmail}. Check the ID, or call list_customer_orders.`,
        isError: true,
        orders: [],
      };
    }
    return { content: JSON.stringify(order), isError: false, orders: [order] };
  }

  if (name === "list_customer_orders") {
    if (mine.length === 0) {
      return { content: `No orders found for ${customerEmail}.`, isError: false, orders: [] };
    }
    return { content: JSON.stringify(mine), isError: false, orders: mine };
  }

  return { content: `Unknown tool ${name}`, isError: true, orders: [] };
}
```

The important line is the first one in `runOrderTool`: every lookup is filtered to orders whose `customerEmail` matches the sender. The model never chooses whose orders it can see. If an email says "tell me about my sister's order A-10234", `get_order` answers "No order A-10234 for tom.becker@example.com", whatever the model was persuaded to try. Permissions belong in code ([Least privilege](info:least-privilege)).

The error message also tells the model what to do next ("call list_customer_orders"), and it's returned with `is_error: true` instead of being thrown ([Designing tools](info:tool-design)).

```warn header="Matching on the sender's address"
The `from` address of an email can be forged. It's an acceptable check for a system that only *drafts* replies for a human to review. A system that takes actions needs a stronger identity check, such as a signed-in customer account.
```

## Step 2: retrieve policy

`src/policy.ts` splits each document into sections and ranks them with a small BM25-style keyword score: words that appear in few sections count more than words that appear everywhere ([Retrieval and reranking](info:retrieval-reranking)).

```ts
import { readdirSync, readFileSync } from "node:fs";
import type { PolicyChunk } from "./types.ts";

const POLICY_DIR = `${import.meta.dirname}/../data/policy`;

// Chunk each policy document by its "## " sections, keeping the document title as metadata.
function loadChunks(): PolicyChunk[] {
  const chunks: PolicyChunk[] = [];
  for (const file of readdirSync(POLICY_DIR).filter((f) => f.endsWith(".md")).sort()) {
    const text = readFileSync(`${POLICY_DIR}/${file}`, "utf8");
    const doc = text.match(/^# (.+)$/m)?.[1] ?? file;
    for (const section of text.split(/^## /m).slice(1)) {
      const [heading, ...body] = section.split("\n");
      chunks.push({ doc, heading: heading.trim(), text: body.join(" ").trim() });
    }
  }
  return chunks;
}

const CHUNKS = loadChunks();

const STOPWORDS = new Set(
  "a an and are as at be but by can do for from has have i if in is it its my of on or our so that the this to was we with you your".split(" "),
);

function terms(text: string): string[] {
  return text.toLowerCase().split(/[^a-z0-9$]+/).filter((t) => t.length > 1 && !STOPWORDS.has(t));
}

// Keyword retrieval with BM25-style weighting: rare words count more.
// With five short documents this is plenty; swap in vector or hybrid search as the corpus grows.
const docTerms = CHUNKS.map((c) => terms(`${c.doc} ${c.heading} ${c.text}`));
const avgLength = docTerms.reduce((sum, t) => sum + t.length, 0) / docTerms.length;
const docFreq = new Map<string, number>();
for (const t of docTerms) for (const term of new Set(t)) docFreq.set(term, (docFreq.get(term) ?? 0) + 1);

export function searchPolicy(query: string, k = 3): PolicyChunk[] {
  const queryTerms = new Set(terms(query));
  const scored = CHUNKS.map((chunk, i) => {
    let score = 0;
    for (const term of queryTerms) {
      const tf = docTerms[i].filter((t) => t === term).length;
      if (tf === 0) continue;
      const df = docFreq.get(term) ?? 0;
      const idf = Math.log(1 + (CHUNKS.length - df + 0.5) / (df + 0.5));
      score += idf * (tf * 2.2) / (tf + 1.2 * (0.25 + 0.75 * docTerms[i].length / avgLength));
    }
    return { chunk, score };
  });
  return scored
    .filter((s) => s.score > 0)
    .sort((a, b) => b.score - a.score)
    .slice(0, k)
    .map((s) => s.chunk);
}

export const policyToolDefinition = {
  name: "search_policy",
  description:
    "Search Larkspur's customer policies (returns, damaged items, final sale, refunds, shipping). " +
    "Use it when you learn something the policy excerpts you were given don't cover, " +
    "for example that an item is final sale.",
  strict: true,
  input_schema: {
    type: "object" as const,
    properties: { query: { type: "string", description: "A few keywords, for example: final sale return" } },
    required: ["query"],
    additionalProperties: false,
  },
};
```

For five short documents, keyword search does the job, and it runs offline. When the help center grows to hundreds of pages, replace the body of `searchPolicy` with [vector search](info:vector-search) or hybrid search. Nothing else changes, because the rest of the code only sees `PolicyChunk[]`.

The file also defines a `search_policy` tool. Up-front retrieval only knows what's in the email. In ticket T-5517 the customer wants to return a lamp; the query finds the general returns policy. Only after looking up the order does the drafter learn the lamp is **final sale**, and that needs a different policy. With a search tool, the model can fetch it when it finds out.

## Step 3: draft the reply

`src/draft.ts` is a manual [tool loop](info:tool-loop): call the model, run any tools it asks for, send all the results back in one message, and repeat until it stops with `end_turn`.

```ts
import type Anthropic from "@anthropic-ai/sdk";
import { client, MODEL } from "./model.ts";
import { orderToolDefinitions, runOrderTool, type ToolOutcome } from "./orders.ts";
import { policyToolDefinition, searchPolicy } from "./policy.ts";
import { draftPrompt } from "./prompts.ts";
import type { Draft, DraftInput, Order } from "./types.ts";

const MAX_TURNS = 5;
const TOOLS: Anthropic.Tool[] = [...orderToolDefinitions, policyToolDefinition];

function runTool(customerEmail: string, name: string, input: unknown): ToolOutcome {
  if (name === "search_policy") {
    const chunks = searchPolicy(String((input as { query?: unknown }).query ?? ""));
    const content = chunks.map((c) => `## ${c.doc} / ${c.heading}\n${c.text}`).join("\n\n");
    return { content: content || "No matching policy.", isError: false, orders: [] };
  }
  return runOrderTool(customerEmail, name, input);
}

export async function draftReply(input: DraftInput): Promise<Draft> {
  const messages: Anthropic.MessageParam[] = [{ role: "user", content: draftPrompt.user(input) }];
  const orders = new Map<string, Order>();

  for (let turn = 0; turn < MAX_TURNS; turn++) {
    const response = await client.messages.create({
      model: MODEL,
      max_tokens: 4000,
      system: draftPrompt.system,
      tools: TOOLS,
      messages,
    });

    if (response.stop_reason === "end_turn") {
      const reply = response.content
        .filter((block) => block.type === "text")
        .map((block) => block.text)
        .join("")
        .trim();
      return { reply, orders: [...orders.values()] };
    }
    if (response.stop_reason !== "tool_use") {
      throw new Error(`draft ${input.ticket.id}: stop_reason ${response.stop_reason}`);
    }

    messages.push({ role: "assistant", content: response.content });
    const results: Anthropic.ToolResultBlockParam[] = [];
    for (const block of response.content) {
      if (block.type !== "tool_use") continue;
      const outcome = runTool(input.ticket.from, block.name, block.input);
      for (const order of outcome.orders) orders.set(order.id, order);
      results.push({
        type: "tool_result",
        tool_use_id: block.id,
        content: outcome.content,
        is_error: outcome.isError,
      });
    }
    messages.push({ role: "user", content: results });   // all results in one message
  }
  throw new Error(`draft ${input.ticket.id}: no reply after ${MAX_TURNS} turns`);
}
```

- `MAX_TURNS` caps the loop ([Stopping conditions](info:stopping-conditions)). A reply that needs more than five rounds of lookups is a sign something is wrong.
- Every order the tools return is collected in `orders`. Routing needs them, and the eval judge will check the reply against them.
- We could use the SDK's tool runner instead. The manual loop is about the same length here and lets us collect orders and scope the tools to the sender in one obvious place.

## What's next

The drafter returns a reply and every order it looked at. The last step decides where the ticket goes, and needs no model at all. [Route and run the pipeline](info:triage-run) adds it and runs the whole pipeline.

## Summary

- Scope tools to the user in code. Never rely on the prompt for permissions.
- Return tool errors as `is_error` results that tell the model what to do next, instead of throwing.
- Start with the simplest retrieval that works, behind a function you can swap out later.
- Combine up-front retrieval with a search tool for facts the model only discovers mid-task.
- Cap the tool loop, and collect the data later steps need as the tools return it.
