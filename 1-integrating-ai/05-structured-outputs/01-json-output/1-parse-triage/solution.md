```ts
type Triage = {
  category: "shipping" | "returns" | "billing" | "other";
  urgency: "low" | "normal" | "high";
  orderId: string | null;
};

type ParseResult = { ok: true; triage: Triage } | { ok: false; error: string };

const CATEGORIES = ["shipping", "returns", "billing", "other"];
const URGENCIES = ["low", "normal", "high"];

function parseTriage(text: string): ParseResult {
  const start = text.indexOf("{");
  const end = text.lastIndexOf("}");
  if (start === -1 || end < start) {
    return { ok: false, error: "no JSON object in the reply" };
  }

  let value: unknown;
  try {
    value = JSON.parse(text.slice(start, end + 1));
  } catch {
    return { ok: false, error: "the JSON is malformed" };
  }
  if (typeof value !== "object" || value === null) {
    return { ok: false, error: "the JSON is not an object" };
  }

  const v = value as Record<string, unknown>;
  if (!CATEGORIES.includes(v.category as string)) {
    return { ok: false, error: `bad category: ${JSON.stringify(v.category)}` };
  }
  if (!URGENCIES.includes(v.urgency as string)) {
    return { ok: false, error: `bad urgency: ${JSON.stringify(v.urgency)}` };
  }
  if (v.orderId !== null && typeof v.orderId !== "string") {
    return { ok: false, error: `bad orderId: ${JSON.stringify(v.orderId)}` };
  }
  return { ok: true, triage: v as Triage };
}

for (const reply of replies) {
  console.log(parseTriage(reply));
}
```

Output:

```
{
  ok: true,
  triage: { category: 'returns', urgency: 'high', orderId: 'A-10871' }
}
{
  ok: true,
  triage: { category: 'billing', urgency: 'normal', orderId: null }
}
{ ok: false, error: 'bad category: "Returns"' }
{ ok: false, error: 'bad urgency: "urgent"' }
{ ok: false, error: 'bad orderId: 10871' }
{ ok: false, error: 'no JSON object in the reply' }
{ ok: false, error: 'no JSON object in the reply' }
```

Returning a result object instead of throwing makes failure a normal, visible path: the caller has to handle `ok: false`, and the `error` string is ready for your logs.

The cut-off reply has no closing `}`, so it fails at the first check. If it had been cut off after a nested object, the slice would still fail in `JSON.parse`. Either way, check `stop_reason` before you parse: a `max_tokens` reply should never reach this function.

The final `v as Triage` cast is safe here, because every field has just been checked. That's the difference from casting `JSON.parse` output directly.
