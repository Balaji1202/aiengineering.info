# Chunking

Our policy corpus so far has been seven short paragraphs, one vector each. Real documents are longer: a returns page with several sections, a 40-page supplier contract, a help center with hundreds of articles. Before you embed them, you split them into smaller pieces called **chunks**. How you split them has a large effect on what retrieval finds.

## Why not embed whole documents?

Three reasons:

- **One vector can't hold a whole document.** An embedding is one point in space. For a page that covers return windows, damaged items, final sale and refunds, that point lands somewhere in the middle of all four topics, and is close to none of them. A question about refunds matches a refunds *section* much better than the whole page.
- **Embedding models have input limits.** Text past the limit is cut off (or rejected), so the end of a long document never makes it into the vector.
- **The prompt pays for every token.** Retrieval sends the chunk to the model. If the answer is in one paragraph, sending 20 pages costs money and latency, and buries the useful part in noise ([Keeping context small](info:small-context)).

Smaller chunks aren't automatically better, though. A chunk that's too small loses the context that makes it meaningful. "Refunds over $100 are reviewed by a manager" is useful. "They're reviewed by a manager" is not, because "they" is in the previous chunk.

## The document

Here is Larkspur's returns page as a markdown file, `docs/returns-policy.md`:

```text
# Returns and refunds

## Return window

You can return most items within 30 days of delivery. Items must be unused and in their original packaging.

To start a return, open your order page and choose "Return an item". We email you a return label.

## Damaged or defective items

If an item arrives damaged or defective, contact us within 30 days of delivery. We email you a free return label, and you choose a replacement or a full refund.

Photos of the damage help us process the claim faster.

## Final sale items

Items marked final sale can't be returned or exchanged.

## Refunds

Refunds go to your original payment method. Once we receive your return, the refund reaches your account in 5-10 business days.

Refunds over $100 are reviewed by a manager before they're issued.
```

## Fixed-size chunks with overlap

The simplest approach cuts the text every N characters. To avoid losing a sentence that falls on a boundary, each chunk repeats the last few characters of the previous one; that's the **overlap**. `chunk-fixed.ts`:

```ts
export function chunkBySize(text: string, size: number, overlap: number): string[] {
  if (overlap >= size) throw new Error("overlap must be smaller than size");
  const chunks: string[] = [];
  for (let start = 0; start < text.length; start += size - overlap) {
    chunks.push(text.slice(start, start + size));
    if (start + size >= text.length) break;
  }
  return chunks;
}
```

Run it on the policy with 200-character chunks and 40 characters of overlap:

```ts
import { readFileSync } from "node:fs";
import { chunkBySize } from "./chunk-fixed.ts";

const text = readFileSync("docs/returns-policy.md", "utf8");
const chunks = chunkBySize(text, 200, 40);

console.log(text.length, "characters ->", chunks.length, "chunks");
for (const chunk of chunks.slice(0, 3)) {
  console.log("---");
  console.log(chunk);
}
```

```
784 characters -> 5 chunks
---
# Returns and refunds

## Return window

You can return most items within 30 days of delivery. Items must be unused and in their original packaging.

To start a return, open your order page and choose
---
 return, open your order page and choose "Return an item". We email you a return label.

## Damaged or defective items

If an item arrives damaged or defective, contact us within 30 days of delivery. 
---
 contact us within 30 days of delivery. We email you a free return label, and you choose a replacement or a full refund.

Photos of the damage help us process the claim faster.

## Final sale items

I
```

Look at the third chunk. It says "contact us within 30 days" and "free return label", but the words "damaged or defective" are in the previous chunk. A question about a broken lamp may never find it. The chunk also ends with a stray `I` from the next section.

Fixed-size chunking is fast and works on any text, which makes it a reasonable fallback for text with no structure (chat logs, OCR output). Real implementations cut on sentence or paragraph boundaries rather than mid-word, and count tokens rather than characters. But whenever your documents *have* structure, use it.

## Chunk by structure

Most business documents have structure already: headings in markdown and HTML, sections in contracts, questions in an FAQ, rows in a table. The author put related text together. Splitting along their lines keeps each chunk about one thing. `chunk-markdown.ts`:

```ts
export type Chunk = {
  id: string;        // "returns-policy#refunds"
  docId: string;     // "returns-policy"
  heading: string;   // "Refunds"
  text: string;
};

export function chunkMarkdown(docId: string, markdown: string): Chunk[] {
  const docTitle = markdown.match(/^# (.+)$/m)?.[1] ?? docId;
  const sections = markdown.split(/^## /m).slice(1);   // drop the part before the first "## "

  return sections.map((section) => {
    const [heading, ...body] = section.split("\n");
    const slug = heading.toLowerCase().replace(/[^a-z0-9]+/g, "-").replace(/^-|-$/g, "");
    return {
      id: `${docId}#${slug}`,
      docId,
      heading,
      text: `${docTitle} > ${heading}\n\n${body.join("\n").trim()}`,
    };
  });
}
```

```ts
import { readFileSync } from "node:fs";
import { chunkMarkdown } from "./chunk-markdown.ts";

const markdown = readFileSync("docs/returns-policy.md", "utf8");

for (const chunk of chunkMarkdown("returns-policy", markdown)) {
  console.log(chunk.id, `(${chunk.text.length} chars)`);
}

console.log("---");
console.log(chunkMarkdown("returns-policy", markdown)[3].text);
```

```
returns-policy#return-window (243 chars)
returns-policy#damaged-or-defective-items (266 chars)
returns-policy#final-sale-items (95 chars)
returns-policy#refunds (226 chars)
---
Returns and refunds > Refunds

Refunds go to your original payment method. Once we receive your return, the refund reaches your account in 5-10 business days.

Refunds over $100 are reviewed by a manager before they're issued.
```

Each chunk is one complete section. The sizes vary (95 to 266 characters), and that's fine: a short section is a short chunk.

Notice the first line of each chunk: `Returns and refunds > Refunds`. That's a **context header**, the document title and heading path, put in front of the text before embedding. A section titled "Exceptions" means nothing alone; "Returns and refunds > Final sale items > Exceptions" tells both the embedding model and the LLM what it's about. It's one of the cheapest improvements you can make.

```smart header="Contextual chunk embeddings"
Some embedding models take the whole document into account when they embed each chunk, so a chunk can "know" what document it came from without a hand-written header. Voyage AI's `voyage-context-4` is one; see Anthropic's [embeddings guide](https://platform.claude.com/docs/en/build-with-claude/embeddings). Another approach is to ask an LLM to write a one-sentence context for each chunk before embedding it. Both cost more at indexing time; measure whether they help on your data.
```

## Keep metadata with every chunk

A chunk isn't just text. Store with it everything you'll need later:

- **Where it came from:** document id, title, heading, URL. You need them for [citations](info:rag) and to debug retrieval.
- **What you filter on:** region, product line, language, the date the policy took effect, who may see it ([Vector search](info:vector-search#metadata-filters)).
- **How to update it:** a hash of the text, and the embedding model name, so you re-embed only what changed.

A stable chunk id such as `returns-policy#refunds` makes updates simple: when the document changes, re-chunk it, upsert chunks by id, and delete ids that no longer exist.

## How big should chunks be?

There's no universal answer, but there are clear trade-offs:

| | Smaller chunks | Larger chunks |
|---|---|---|
| Retrieval precision | Higher: each vector is about one thing | Lower: topics blur together |
| Context per chunk | Less: pronouns and references may break | More: self-contained |
| Tokens sent to the model | Fewer per chunk, but you may need more chunks | More |
| Number of vectors | More | Fewer |

Common starting points are a few hundred tokens per chunk, with sections or paragraphs as natural boundaries, and a small overlap when you split long sections. Then measure: build a set of real questions with the chunks that answer them, and compare chunking strategies by retrieval recall ([Retrieval and reranking](info:retrieval-reranking)). Chunking choices that "look right" often lose to simpler ones on your actual questions.

```warn header="Tables, lists and code"
Splitting in the middle of a table or a numbered list destroys it: a table row without its header row is a list of unlabeled values. Keep tables whole, or repeat the header row in every chunk. The same goes for code blocks and step-by-step instructions.
```

## Summary

- Split documents into chunks before embedding: one vector per topic retrieves better, fits model limits, and keeps prompts small.
- Fixed-size chunks with overlap work on any text but cut through sentences and sections; use them only when there's no structure.
- Prefer chunking by structure (headings, sections, FAQ entries), and add a context header with the document title and heading path.
- Store metadata with every chunk: source for citations, fields for filters, a hash and model name for updates. Use stable chunk ids.
- Chunk size is a trade-off between precision and context. Start with sections of a few hundred tokens and measure recall on real questions.
