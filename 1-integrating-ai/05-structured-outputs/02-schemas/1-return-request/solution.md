```ts
import Anthropic from "@anthropic-ai/sdk";
import { zodOutputFormat } from "@anthropic-ai/sdk/helpers/zod";
import { z } from "zod";

const client = new Anthropic();

const ReturnRequest = z.object({
  orderId: z.string().nullable().describe("Order ID like A-10234, or null if the email has none"),
  items: z.array(z.object({
    name: z.string().describe("The product as the customer describes it"),
    reason: z.enum(["damaged", "defective", "wrong_item", "changed_mind", "other"]),
  })).describe("Every item the customer wants to return"),
  resolution: z.enum(["refund", "replacement", "undecided"]),
  question: z.string().nullable().describe("A direct question the customer asks, or null"),
});
type ReturnRequest = z.infer<typeof ReturnRequest>;

const email = `Hi, order A-10234: the oak side table arrived with a cracked leg, and the
two cushions are a different blue than the photos. I'd like my money back for both.
How long does a refund take? - Maya`;

const response = await client.messages.parse({
  model: "claude-opus-5-6",
  max_tokens: 2000,
  messages: [{
    role: "user",
    content: `Extract the return request from this customer email.\n\n<email>\n${email}\n</email>`,
  }],
  output_config: { format: zodOutputFormat(ReturnRequest) },
});

if (response.stop_reason !== "end_turn" || !response.parsed_output) {
  throw new Error(`No usable output: ${response.stop_reason}`);
}
const request: ReturnRequest = response.parsed_output;
console.log(JSON.stringify(request, null, 2));
```

A typical result:

```json
{
  "orderId": "A-10234",
  "items": [
    { "name": "oak side table", "reason": "damaged" },
    { "name": "cushions", "reason": "wrong_item" }
  ],
  "resolution": "refund",
  "question": "How long does a refund take?"
}
```

Some choices worth noting:

- `orderId` and `question` are nullable, so an email without them doesn't force the model to invent something.
- `undecided` and `other` are escape hatches. Without them, a customer who hasn't decided yet would be filed as wanting a refund.
- The cushions are a judgment call: "a different blue than the photos" could be `wrong_item` or `other`, and you may see either. That's a *value* question, not a shape question. The schema can't settle it; your prompt, and later your [eval](info:first-eval), can.
