# Asking for JSON

So far the model has answered in prose, and a person has read the answer. Most AI features don't work that way. The answer goes to *code*: a router that picks a queue, a database column, a function that decides whether to issue a refund. Code needs fields, not sentences.

In this article we ask the model for JSON the simple way, with a prompt, and look at everything that goes wrong. The next two articles fix those problems one by one.

## Why free text breaks code

Larkspur's support team wants every incoming ticket tagged with a category, an urgency and the order ID it mentions. Ask for that in plain words and a typical reply looks like this:

```
This looks like a returns issue. The customer received the wrong lamp (order A-10871)
and needs a replacement before Friday, so I'd treat it as high urgency.
```

A person gets all three facts at a glance. Code doesn't. You could search the text for "returns" and a pattern like `A-\d{5}`, but the next reply might say "an exchange", put the urgency first, or mention two order IDs. Every new phrasing breaks the parser, and you only find out in production.

The fix is to agree on a format that code can read. JSON is the natural choice: every language parses it, and it maps directly to a TypeScript type.

## Asking for JSON in the prompt

The simplest approach is to describe the JSON you want, and say you want nothing else:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const ticket = `Subject: Wrong lamp
Hi, order A-10871 came today but it's the brass lamp, not the black one I ordered.
I need the right one before Friday, we're hosting. - Sam`;

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 2000,
  messages: [{
    role: "user",
    content: `Classify this support ticket.

Reply with a JSON object only, no other text, in exactly this shape:
{"category": "shipping" | "returns" | "billing" | "other", "urgency": "low" | "normal" | "high", "orderId": string or null}

<ticket>
${ticket}
</ticket>`,
  }],
});

const text = response.content
  .filter((block) => block.type === "text")
  .map((block) => block.text)
  .join("");

const triage = JSON.parse(text);
console.log(triage.category, triage.urgency, triage.orderId);
```

A typical result:

```
returns high A-10871
```

The prompt does three useful things. It lists the allowed values for each field, it says what to do when there's no order ID (`null`), and it wraps the ticket in `<ticket>` tags so the model can't confuse the customer's words with your instructions (see [Prompt basics](info:prompt-basics)).

Most of the time this works. "Most of the time" is the problem.

## What goes wrong

Run the same prompt over a few hundred real tickets and you'll meet each of these.

**Extra text around the JSON.** The model wraps the object in a Markdown code fence, or adds a friendly sentence first:

~~~
```json
{"category": "returns", "urgency": "high", "orderId": "A-10871"}
```
~~~

`JSON.parse` rejects the whole string:

```
SyntaxError: Unexpected token '`', "```json
{""... is not valid JSON
```

**A different shape.** The JSON parses, but it isn't what you asked for: `"Returns"` with a capital R, an urgency of `"urgent"`, a key called `order_id` instead of `orderId`. Nothing throws. The wrong value flows straight into your router.

**Cut-off output.** If the reply hits `max_tokens`, the JSON ends mid-value:

```
SyntaxError: Unterminated string in JSON at position 28 (line 1 column 29)
```

Always check `stop_reason` before parsing, as in [Your first request](info:first-request#stop_reason-says-why-it-stopped).

**A refusal or a question.** For an odd ticket, the model may answer "I can't determine the category from this message" instead of JSON. That's a reasonable answer to a person and a crash for your code.

```warn header="A type annotation is not a check"
`const triage = JSON.parse(text) as Triage;` compiles, and your editor will happily autocomplete `triage.urgency`. But TypeScript types disappear at runtime (see [TypeScript essentials](info:typescript-essentials#unknown-any-and-validating-data)). If the model sent `"urgent"`, your `Triage` object holds `"urgent"`, and a `switch` over the three allowed values silently matches nothing.
```

## Defending in code

You can make prompt-based JSON much sturdier with two small functions. The first finds the JSON object inside whatever text came back:

```ts
function extractJson(text: string): unknown {
  const start = text.indexOf("{");
  const end = text.lastIndexOf("}");
  if (start === -1 || end < start) {
    throw new Error(`No JSON object found in: ${text.slice(0, 80)}`);
  }
  return JSON.parse(text.slice(start, end + 1));
}
```

Note the return type: `unknown`, not `Triage`. That forces the second step, which checks the shape at runtime:

```ts
type Triage = {
  category: "shipping" | "returns" | "billing" | "other";
  urgency: "low" | "normal" | "high";
  orderId: string | null;
};

function isTriage(value: unknown): value is Triage {
  if (typeof value !== "object" || value === null) return false;
  const v = value as Record<string, unknown>;
  return ["shipping", "returns", "billing", "other"].includes(v.category as string)
    && ["low", "normal", "high"].includes(v.urgency as string)
    && (v.orderId === null || typeof v.orderId === "string");
}

console.log(isTriage({ category: "returns", urgency: "high", orderId: "A-10871" }));   // true
console.log(isTriage({ category: "Returns", urgency: "urgent", order_id: "A-10871" })); // false
```

`value is Triage` is a *type predicate*: after `if (isTriage(data))`, TypeScript treats `data` as a `Triage`, and this time the type is backed by a real check.

When the check fails, you have options: retry the request, fall back to a default queue, or send the ticket to a person. [Repairing bad output](info:output-repair) turns this into a proper loop.

```warn header="Prefill no longer works"
Older tutorials force JSON by *prefilling* the reply: they add an assistant message containing `{` so the model has to continue the object. Current Claude models reject a request that ends with an assistant message, with a 400 error. Use instructions, and better, the structured outputs in the next article.
```

## Where this leaves us

Prompt-based JSON plus a hand-written validator is a real technique, and it works with any model, including ones that have no structured output feature. But notice how much code it took for three fields, and that the validator only *detects* bad output. It doesn't prevent it.

The model's API can do better. With **structured outputs** you send a JSON Schema with the request, and the API makes the model's output follow it. That removes the fences, the renamed keys and the invented enum values in one step. It's the subject of [Schemas and structured outputs](info:schemas).

```smart header="Other providers"
Every major provider has the same problem and a similar fix. OpenAI and Gemini both offer a "JSON mode" that guarantees syntactically valid JSON, and a stricter mode that follows a schema you provide. JSON mode alone only fixes the first problem above, not the shape.
```

## Summary

- Code needs fields, not prose. Ask the model for JSON when its answer feeds a program.
- Describe the exact shape in the prompt: field names, allowed values, and what to use when a value is missing.
- Prompt-only JSON fails in predictable ways: extra text around it, a different shape, cut-off output, refusals.
- Treat parsed JSON as `unknown` and check it at runtime. A TypeScript cast checks nothing.
- Prefilling the reply with `{` is rejected by current Claude models. Structured outputs, next, are the reliable fix.
