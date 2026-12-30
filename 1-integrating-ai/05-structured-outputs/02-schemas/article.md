# Schemas and structured outputs

In [Asking for JSON](info:json-output) the prompt *described* the JSON we wanted, and our code checked whether the model had listened. **Structured outputs** move the shape out of the prompt and into the API: you send a JSON Schema with the request, and the model's output is held to it.

That removes a whole class of bugs. No code fences, no friendly preamble, no `"Returns"` when you allowed `"returns"`, no missing keys. What's left to check is smaller, and we'll get to it at the end.

## How it works

Normally a model can write any token next. With structured outputs, the API compiles your schema into a set of rules and, at each step, only lets the model write tokens that keep the output valid against the schema. If the schema says `urgency` is one of `low`, `normal` or `high`, `"urgent"` is simply not a possible output.

Two things follow from that:

- A response that **finishes normally** (`stop_reason: "end_turn"`) is valid JSON that matches your schema.
- The schema has to be something the API can compile. Not every JSON Schema feature is supported, as we'll see below.

## A schema in the request

Here's the triage request from the previous article, with the format moved into `output_config.format`:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();
const ticket = "order A-10871 came with the wrong lamp, need it by Friday";

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 2000,
  messages: [{ role: "user", content: `Classify this support ticket.\n\n<ticket>\n${ticket}\n</ticket>` }],
  output_config: {
    format: {
      type: "json_schema",
      schema: {
        type: "object",
        properties: {
          category: { type: "string", enum: ["shipping", "returns", "billing", "other"] },
          urgency: { type: "string", enum: ["low", "normal", "high"] },
          orderId: { type: ["string", "null"], description: "Order ID like A-10234, or null if there is none" },
        },
        required: ["category", "urgency", "orderId"],
        additionalProperties: false,
      },
    },
  },
});

if (response.stop_reason !== "end_turn") {
  throw new Error(`No usable output: ${response.stop_reason}`);
}
const text = response.content.findLast((block) => block.type === "text");
console.log(JSON.parse(text!.text));
```

A typical result:

```
{ category: 'returns', urgency: 'high', orderId: 'A-10871' }
```

The prompt got shorter: it no longer explains the format, because the schema does. A few details matter:

- **`additionalProperties: false`** is required on every object. It's what stops the model adding keys you didn't ask for.
- **`required`** lists every key. A missing value is expressed as `null`, which the schema allows with `"type": ["string", "null"]`.
- **`description`** is read by the model. Use it to say what a field means and what format you expect, just as you would in a prompt.
- We read the **last** `text` block. A response can also contain a `thinking` block (see [Thinking and effort](info:thinking-and-effort)); the JSON is in the text.

## Zod and messages.parse()

Writing JSON Schema by hand gets tedious, and you still have to write a TypeScript type that matches it. The SDK can do both from one [Zod](https://zod.dev) schema. Install Zod first:

```bash
npm install zod
```

Then define the shape once and call `client.messages.parse()` instead of `create()`:

```ts
import Anthropic from "@anthropic-ai/sdk";
import { zodOutputFormat } from "@anthropic-ai/sdk/helpers/zod";
import { z } from "zod";

const client = new Anthropic();

const Triage = z.object({
  category: z.enum(["shipping", "returns", "billing", "other"]),
  urgency: z.enum(["low", "normal", "high"]),
  orderId: z.string().nullable().describe("Order ID like A-10234, or null if there is none"),
  summary: z.string().describe("One sentence for the support agent"),
});
type Triage = z.infer<typeof Triage>;

const ticket = `Subject: Wrong lamp
Hi, order A-10871 came today but it's the brass lamp, not the black one I ordered.
I need the right one before Friday, we're hosting. - Sam`;

const response = await client.messages.parse({
  model: "claude-opus-5-6",
  max_tokens: 2000,
  messages: [{ role: "user", content: `Classify this support ticket.\n\n<ticket>\n${ticket}\n</ticket>` }],
  output_config: { format: zodOutputFormat(Triage) },
});

if (response.stop_reason !== "end_turn" || !response.parsed_output) {
  throw new Error(`No usable output: ${response.stop_reason}`);
}
const triage: Triage = response.parsed_output;
console.log(triage);
```

A typical result:

```
{
  category: 'returns',
  urgency: 'high',
  orderId: 'A-10871',
  summary: 'Customer received a brass lamp instead of the black one and needs the right lamp before Friday.'
}
```

`zodOutputFormat` converts the Zod schema to JSON Schema (adding `additionalProperties: false` and `required` for you), and `parse()` runs the reply through `JSON.parse` and then through Zod. `response.parsed_output` is typed as `Triage`, so there's no cast anywhere.

If you're coming from Java, Zod plays the role of Bean Validation annotations plus Jackson: one definition gives you the type, the wire format and the runtime check.

## What schemas can't express

The API supports the core of JSON Schema: objects, arrays, strings, numbers, booleans, `null`, `enum`, `const`, `anyOf`, `$ref`, and string formats such as `date`, `email` and `uuid`. It does **not** enforce:

- number ranges (`minimum`, `maximum`),
- string lengths (`minLength`, `maxLength`),
- complex array constraints,
- recursive schemas.

The SDK handles this for Zod schemas, and treats regex patterns (`z.string().regex(...)`) the same way. It removes those constraints from the schema it sends, moves them into the field's description as a hint, and checks them itself when it parses the reply. Here's what `zodOutputFormat` sends for `z.string().max(200)`:

```json
"summary": { "type": "string", "description": "{maxLength: 200}" }
```

So the model sees the limit, but the API can't force it. A 250-character summary is a valid response from the API's point of view and a failed `parse()` from yours. Keep that in mind; it's one of the cases [Repairing bad output](info:output-repair) deals with.

```warn header="Maps come back empty"
`z.record(z.string(), z.number())` (a map with arbitrary keys) is sent as an object with no properties and `additionalProperties: false`. The only valid value is `{}`, and that's what you get, with no error. List the keys you expect, or use an array of `{ key, value }` objects.
```

A raw schema in `output_config` is sent exactly as written. Keywords that aren't part of JSON Schema, such as OpenAPI's `nullable: true`, are rejected by current models with a 400. Write `"type": ["string", "null"]` instead.

## Check the stop reason first

A schema guarantees the shape of a *finished* reply. Some replies don't finish:

| `stop_reason` | What you get | What to do |
|---|---|---|
| `end_turn` | Valid JSON matching the schema | Parse and use it |
| `max_tokens` | JSON cut off mid-value | Raise `max_tokens`; don't parse |
| `refusal` | Possibly no JSON at all | Don't parse; see [Errors, rate limits and retries](info:api-errors) |
| `schema_enforcement_failed` | The model never produced valid output; `content` may be empty or cut short | Discard it; sending the same request again often works |

`messages.parse()` throws an error if the JSON is cut short or fails Zod validation, and leaves `parsed_output` as `null` if there's no text. That's safe, but it throws *before* you can look at `stop_reason`. When you want to handle each case yourself, use `create()` with the same format object, check the stop reason, and then call the format's own `parse()`:

```ts
const format = zodOutputFormat(Triage);

export async function triageTicket(ticket: string): Promise<Triage> {
  for (let attempt = 1; attempt <= 2; attempt++) {
    const response = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 2000,
      messages: [{ role: "user", content: `Classify this support ticket.\n\n<ticket>\n${ticket}\n</ticket>` }],
      output_config: { format },
    });

    if (response.stop_reason === "schema_enforcement_failed") {
      continue;   // discard this response and try once more
    }
    if (response.stop_reason !== "end_turn") {
      throw new Error(`No usable output: ${response.stop_reason}`);   // max_tokens, refusal
    }

    const text = response.content.findLast((block) => block.type === "text");
    if (!text) throw new Error("Empty reply");
    return format.parse(text.text);   // JSON.parse + Zod validation; throws if either fails
  }
  throw new Error("The output never matched the schema");
}
```

A `schema_enforcement_failed` response is billed like any other, and the SDK doesn't retry it for you. If it keeps happening for one kind of input, check that the prompt and the schema agree: a prompt that asks for a "list of reasons" next to a schema with a single `reason` string is asking for trouble.

```warn header="Give every answer a place in the schema"
If the ticket has no order ID and your schema says `orderId: z.string()`, the model *must* write a string, so it invents one. Allow `null` wherever the input might lack a value, and include an escape hatch such as an `"other"` category. A schema with no room for "I don't know" turns uncertainty into confident nonsense.
```

## Practical notes

- **Leave room in `max_tokens`.** The model thinks before it writes, and thinking counts toward the limit. Allow about twice the output you expect.
- **The first request with a new schema is slower**, because the API compiles it. Compiled schemas are cached, so later requests with the same schema skip most of that.
- **Keep schemas small and flat.** Every field is something the model has to get right. Ask for what your code uses, not everything you can think of.
- **Tool inputs can use schemas too.** Setting `strict: true` on a tool holds the model's tool arguments to the tool's schema. We'll use it in [Designing good tools](info:tool-design).

```smart header="Other providers"
OpenAI calls this "structured outputs" too, with `response_format` / `text.format` set to a JSON Schema and `strict: true`; Gemini takes a `responseSchema`. The supported subset of JSON Schema differs between providers, so a schema that works on one may be rejected by another. The Zod-first approach carries over: most provider SDKs accept a Zod or JSON Schema definition.
```

## Summary

- Structured outputs hold the model's reply to a JSON Schema you send in `output_config.format`.
- Define the shape once in Zod; `zodOutputFormat` + `client.messages.parse()` give you the JSON Schema, the TypeScript type and runtime validation.
- Every object needs `additionalProperties: false` and every key in `required`; use `null` for missing values.
- Length, range and pattern constraints aren't enforced by the API. The SDK checks them when it parses, so `parse()` can still fail.
- Check `stop_reason` before parsing. `schema_enforcement_failed` means discard and try again.
- A valid shape isn't a correct answer. The next article checks the values.
