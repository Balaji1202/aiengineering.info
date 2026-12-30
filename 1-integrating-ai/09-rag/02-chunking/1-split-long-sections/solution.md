```ts
import { readFileSync } from "node:fs";
import { chunkMarkdown, type Chunk } from "./chunk-markdown.ts";

export function chunkMarkdownMax(docId: string, markdown: string, maxChars: number): Chunk[] {
  const result: Chunk[] = [];
  for (const section of chunkMarkdown(docId, markdown)) {
    if (section.text.length <= maxChars) {
      result.push(section);
      continue;
    }
    const [header, ...paragraphs] = section.text.split("\n\n");   // header = "Title > Heading"
    let current: string[] = [];
    const flush = () => {
      if (current.length === 0) return;
      result.push({
        ...section,
        id: `${section.id}-${result.filter((c) => c.heading === section.heading).length + 1}`,
        text: `${header}\n\n${current.join("\n\n")}`,
      });
      current = [];
    };
    for (const paragraph of paragraphs) {
      const candidate = `${header}\n\n${[...current, paragraph].join("\n\n")}`;
      if (candidate.length > maxChars) flush();
      current.push(paragraph);   // a single paragraph longer than maxChars stays whole
    }
    flush();
  }
  return result;
}

const markdown = readFileSync("docs/returns-policy.md", "utf8");
for (const chunk of chunkMarkdownMax("returns-policy", markdown, 200)) {
  console.log(chunk.id, chunk.text.length);
}
```

```
returns-policy#return-window-1 144
returns-policy#return-window-2 134
returns-policy#damaged-or-defective-items-1 210
returns-policy#damaged-or-defective-items-2 104
returns-policy#final-sale-items 95
returns-policy#refunds-1 158
returns-policy#refunds-2 97
```

The code reuses `chunkMarkdown` and only splits what's too long, so short sections keep their original ids.

The first paragraph of "Damaged or defective items" plus its header is 210 characters, over the limit. This solution keeps it whole: a paragraph is usually one thought, and cutting it mid-sentence does more harm than a chunk that's slightly too big. If paragraphs can be truly huge (a whole page with no blank lines), fall back to splitting that paragraph by sentences, as in the next task.

Note what we *didn't* do: split "Refunds over $100 are reviewed by a manager" away from its header. Because every piece repeats `Returns and refunds > Refunds`, that sentence still makes sense on its own.
