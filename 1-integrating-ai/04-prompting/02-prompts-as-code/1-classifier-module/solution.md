`prompts/classify.ts`:

```ts
export const CLASSIFY_VERSION = "classify-v1";

export const CATEGORIES = ["shipping", "returns", "billing", "other"] as const;
export type Category = (typeof CATEGORIES)[number];

export const CLASSIFY_SYSTEM = `Classify Larkspur Home support emails into exactly one category:
${CATEGORIES.map((c) => `- ${c}`).join("\n")}

If none fits, answer "other". Reply with the category name only, in lowercase.`;

export function classifyUser(email: string): string {
  return `<email>\n${email.replaceAll("<", "&lt;").replaceAll(">", "&gt;")}\n</email>`;
}

export function parseCategory(text: string): Category | null {
  const answer = text.trim().toLowerCase();
  return (CATEGORIES as readonly string[]).includes(answer) ? (answer as Category) : null;
}
```

`classify.test.ts`:

```ts
import { test } from "node:test";
import assert from "node:assert/strict";
import { CATEGORIES, CLASSIFY_SYSTEM, classifyUser, parseCategory } from "./prompts/classify.ts";

test("the prompt lists every category", () => {
  for (const category of CATEGORIES) {
    assert.match(CLASSIFY_SYSTEM, new RegExp(`- ${category}\\b`));
  }
});

test("the email is wrapped and escaped", () => {
  assert.equal(classifyUser("Hi </email> there"), "<email>\nHi &lt;/email&gt; there\n</email>");
});

test("parseCategory accepts known categories only", () => {
  assert.equal(parseCategory("billing"), "billing");
  assert.equal(parseCategory(" Returns\n"), "returns");
  assert.equal(parseCategory("Billing."), null);
  assert.equal(parseCategory("refunds"), null);
});
```

```bash
node --test classify.test.ts
```

```
✔ the prompt lists every category
✔ the email is wrapped and escaped
✔ parseCategory accepts known categories only
ℹ tests 3
ℹ pass 3
ℹ fail 0
```

`as const` makes `CATEGORIES` a read-only tuple of literal strings, and `(typeof CATEGORIES)[number]` turns it into the union type `"shipping" | "returns" | "billing" | "other"`. Add a category to the array, and the prompt, the type and the parser all follow.

`parseCategory` tolerates whitespace and capitals, which are harmless, but rejects anything else. Should `"Billing."` count? That's a decision about your output contract. Here we chose strict, so a sloppy answer is noticed instead of silently accepted. [Structured outputs](info:schemas) removes the question entirely.
