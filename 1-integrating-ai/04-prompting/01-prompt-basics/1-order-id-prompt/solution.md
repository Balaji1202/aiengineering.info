```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const SYSTEM = `You extract order IDs from Larkspur Home support emails so they can be looked up
in the order database.

Larkspur order IDs are the letter A, a hyphen, and five digits, for example A-10234.
Customers often write them differently: "a10234", "order #10234", "A 10234".
Normalize what you find to the A-12345 form.

Reply with the order ID only. If the email contains no order ID, or you aren't sure
a number is an order ID (it could be a phone number or a price), reply with: none

<examples>
<example>
<email>Hi, my order a10871 hasn't shipped yet.</email>
<answer>A-10871</answer>
</example>
<example>
<email>The chair I bought last week squeaks. Call me at 555-10234.</email>
<answer>none</answer>
</example>
</examples>`;

async function extractOrderId(email: string): Promise<string | null> {
  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1000,
    output_config: { effort: "low" },
    system: SYSTEM,
    messages: [{ role: "user", content: `<email>\n${email}\n</email>` }],
  });
  if (response.stop_reason !== "end_turn") return null;

  const text = response.content
    .filter((block) => block.type === "text")
    .map((block) => block.text)
    .join("")
    .trim();
  return /^A-\d{5}$/.test(text) ? text : null;
}

console.log(await extractOrderId("Where is order #10234? It's been two weeks."));   // A-10234
console.log(await extractOrderId("Do you deliver to Alaska?"));                      // null
```

What changed compared to the original prompt:

- **Task and purpose**: the model knows the IDs will be looked up in a database, so a wrong ID is worse than none.
- **Context**: it knows what a Larkspur order ID looks like and the common ways customers mangle it.
- **Output format**: the ID only, normalized.
- **A way out**: `none` when there's no ID or it's unsure. The phone-number example shows a tricky case.
- **Separation**: the email is wrapped in `<email>` tags in the user message, the instructions live in the system prompt.

`effort: "low"` fits a simple extraction task ([Thinking and effort](info:thinking-and-effort)).

The code doesn't trust the answer blindly: the regular expression accepts only a well-formed ID, so "none", or any unexpected text, becomes `null`. Checking the model's output in code is a habit worth building now; [Structured outputs](info:json-output) takes it further.
