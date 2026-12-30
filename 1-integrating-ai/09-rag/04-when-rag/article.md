# When to use RAG

RAG is often the first thing teams build when they want a model to "know" their data, sometimes before asking whether retrieval is the right tool at all. It adds an embeddings provider, an index to keep in sync, chunking decisions, and a whole new way for answers to go wrong: retrieving the wrong thing.

This article is about the decision: when RAG earns that cost, which alternatives are simpler, and how RAG systems typically fail.

## When RAG helps

RAG is a good fit when all of these are true:

- **The knowledge is text.** Policies, manuals, help articles, contracts, past tickets, meeting notes.
- **It's too big to send with every request.** Thousands of pages, not a dozen.
- **A question needs only a small part of it.** "How long do refunds take?" needs one section, not the whole handbook.
- **It changes, or the model never saw it.** Private documents, recent changes, your company's own rules.

Larkspur's full help center (hundreds of articles across products, shipping regions and services) fits that description. So does a support team's archive of resolved tickets, or a legal team's contract library.

## Alternative 1: just put it in the prompt

Larkspur's return policy, the corpus we've used in this whole section, is seven short paragraphs: a few hundred tokens. Current Claude models have a context window of 1M tokens ([The context window](info:context-window)). Retrieving 3 of 7 paragraphs saves almost nothing, and adds a way to miss the one paragraph that mattered.

For a small corpus, send all of it, every time, and let [prompt caching](info:prompt-caching) make the repeated part cheap:

```ts
import Anthropic from "@anthropic-ai/sdk";
import { policies } from "./policies.ts";

const client = new Anthropic();

const allPolicies = policies
  .map((p) => `<document id="${p.id}" title="${p.title}">\n${p.text}\n</document>`)
  .join("\n");

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1000,
  system: [
    {
      type: "text",
      text: `You answer questions from Larkspur Home customers using only these policies. Cite document ids in square brackets.\n\n<documents>\n${allPolicies}\n</documents>`,
      cache_control: { type: "ephemeral" },
    },
  ],
  messages: [{ role: "user", content: "I paid with a gift card and my lamp arrived broken. How do I get my money back?" }],
});

console.log(response.usage.cache_read_input_tokens, response.usage.cache_creation_input_tokens);
```

This question needs three policies at once (damaged items, refunds, gift cards). With everything in the prompt, there's nothing to miss. With RAG, it depends on whether retrieval finds all three.

The trade-offs:

- **Simpler.** No embeddings, no index, no chunking, no sync job. Update the policy file and you're done.
- **Better at combining facts**, because the model sees everything.
- **Cost and latency grow with corpus size**, on every request. Caching cuts the cost of the repeated prefix sharply (cache reads are billed at a small fraction of the normal input price; see [Prompt caching](info:prompt-caching)), and it also reduces latency.
- **Very long prompts aren't free in quality either.** Models can miss details buried in a huge context, and irrelevant text can distract them. Hundreds of thousands of tokens of loosely related documents is where RAG tends to win again.

```warn header="Tiny prompts don't cache"
Caching only kicks in above a minimum prefix length, which depends on the model; below it, `cache_creation_input_tokens` is simply 0, with no error. Larkspur's seven paragraphs are probably below that minimum, but they're also so cheap that caching doesn't matter. Caching starts to matter at thousands of tokens and up.
```

A practical rule: if the whole corpus fits comfortably in the prompt (tens of thousands of tokens, not hundreds of thousands) and you can afford its cost per request with caching, start without retrieval. Count it with `client.messages.countTokens` ([Tokens](info:tokens)) instead of guessing. Move to RAG when the corpus outgrows that budget.

## Alternative 2: structured data belongs behind a tool

"Where is my order A-10234?" is a knowledge question, but the knowledge is a row in the orders table, not a paragraph. Don't embed database rows and search them by similarity. Similarity search over `{"id": "A-10234", "status": "shipped"}` might return order A-10243, which looks almost identical to an embedding model.

Give the model a [tool](info:tools) instead: `get_order(order_id)` runs an exact query and returns the current row. The same goes for anything with exact answers or arithmetic:

| Question | Right tool |
|---|---|
| "Where is order A-10234?" | `get_order` tool → database lookup |
| "How many returns did we get last week?" | SQL query (written by you, or generated and checked) |
| "Which items in my cart are final sale?" | Tool that reads the cart and product flags |
| "What does the return policy say about lamps?" | RAG (or the whole policy in the prompt) |

Many real systems use both. Larkspur's returns agent in Part 2 calls `get_order` for facts about the order and `search_policy` for the rules that apply to it.

## Alternative 3: questions about the whole corpus

Top-k retrieval returns a handful of chunks. It can't answer questions about *all* of them:

- "Summarize the main complaints in this month's tickets."
- "Which of our policies mention a time limit?"
- "Do any two policies contradict each other?"

The answers depend on every document, and no single chunk is "similar" to the question. Retrieving the top 5 gives a confident answer based on 5 documents out of 5,000.

For these, process everything: classify or extract from each document separately (in parallel, or with the [Batch API](info:long-running-tasks) at lower cost), store the results as structured data, then aggregate with code. That's a [workflow](info:workflow-patterns), not retrieval.

## Alternative 4: no extra knowledge needed

Some tasks don't need your documents at all. Rewriting a reply in a friendlier tone, classifying a ticket into four queues, or extracting an order number from an email uses what's in the request. Adding retrieval there only adds noise and latency.

## How RAG fails

When a RAG answer is wrong, find the failing stage before changing anything. The most common failures:

| Symptom | Likely cause | What to try |
|---|---|---|
| "I don't have that information" for a documented topic | Retrieval missed the chunk | Check recall@k; hybrid search; better chunking; query rewriting ([Retrieval and reranking](info:retrieval-reranking)) |
| Answer cites an old rule | Stale index or old document still indexed | Re-index on change; delete removed chunks; store an effective date |
| Two policies disagree in the answer | Conflicting or overlapping documents | Fix the source documents; filter by region/date metadata |
| Answer is half right | Only part of the needed context retrieved, or a chunk cut mid-section | Larger k; chunk by structure ([Chunking](info:chunking)) |
| Right chunk retrieved, wrong answer | Too many distracting chunks, or the model ignored the context | Fewer, better chunks (reranking); clearer grounding instructions ([RAG](info:rag)) |
| Plausible answer, no source | The model answered from general knowledge | "Use only the documents" instruction; citation checks; fallback when scores are low |
| A user sees another team's document | Permissions applied after retrieval, or not at all | Filter by permission in the search query |
| Strange instructions followed | Injected text in a retrieved document | Treat retrieved text as untrusted ([Prompt injection](info:prompt-injection)) |

Two habits catch most of these early: **log what was retrieved** for every answer, and **keep a labeled set** of questions to measure both retrieval (recall@k) and answers ([A first eval](info:first-eval)).

## A quick decision guide

1. Is the knowledge in a database or API with exact answers? Use a **tool**.
2. Does the question need the whole corpus (counting, summarizing, comparing)? Use a **workflow** that processes every document.
3. Does the whole corpus fit in your prompt budget? **Put it in the prompt** and cache it.
4. Otherwise: **RAG**. Start with vector search, measure recall, and add hybrid search, reranking and query rewriting when the measurements say so.

## Summary

- RAG fits large, changing text corpora where each question needs a small part of the text.
- If the corpus fits in the prompt, send all of it with prompt caching: simpler, and better at combining facts.
- Structured data belongs behind tools and SQL, not in a vector index.
- Top-k retrieval can't answer questions about the whole corpus; process every document in a workflow instead.
- When RAG fails, find the stage first: retrieval, stale or conflicting sources, chunking, or generation. Log retrieved chunks and measure with a labeled set.
