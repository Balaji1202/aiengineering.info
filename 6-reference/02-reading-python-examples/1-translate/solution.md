```ts
import Anthropic from "@anthropic-ai/sdk";
import { zodOutputFormat } from "@anthropic-ai/sdk/helpers/zod";
import { z } from "zod";

const client = new Anthropic({ timeout: 30 * 1000, maxRetries: 3 });

const Urgency = z.object({
  urgency: z.enum(["high", "normal", "low"]),
  reason: z.string(),
});
type Urgency = z.infer<typeof Urgency>;

async function rate(email: string): Promise<Urgency | null> {
  const response = await client.messages.parse({
    model: "claude-opus-5-6",
    max_tokens: 1000,
    system: "Rate the urgency of Larkspur Home support emails.",
    messages: [{ role: "user", content: `<email>\n${email}\n</email>` }],
    output_config: { format: zodOutputFormat(Urgency) },
  });
  return response.parsed_output;
}

const emails = [
  "The dresser arrived broken and I move in tomorrow.",
  "Love the new lamp!",
];

const results = await Promise.all(emails.map((email) => rate(email)));
for (const [i, result] of results.entries()) {
  if (result !== null && result.urgency === "high") {
    console.log(`${emails[i]} -> ${result.reason}`);
  }
}
```

The mapping, line by line:

- `AsyncAnthropic(timeout=30.0, max_retries=3)` becomes `new Anthropic({ timeout: 30 * 1000, maxRetries: 3 })`: one client, camelCase options, and **milliseconds**.
- The Pydantic class becomes a Zod schema. `z.infer` gives you the matching TypeScript type, so `rate` can declare its return type, like the Python `-> Urgency | None`.
- `output_format=Urgency` becomes `output_config: { format: zodOutputFormat(Urgency) }`.
- `f"<email>\n{email}\n</email>"` becomes a template literal.
- `asyncio.gather(*[...])` becomes `Promise.all(emails.map(...))`.
- `zip(emails, results)` has no built-in equivalent; `results.entries()` gives the index, which we use to look up the email.
- `asyncio.run(main())` isn't needed: ES modules allow top-level `await`.

A production version would also check `stop_reason` before trusting `parsed_output`, as [Schemas](info:schemas) explains. The Python original doesn't, and a faithful translation keeps its behavior; improving it is a separate step.
