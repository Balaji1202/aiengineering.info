```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

export async function checkModel(id: string): Promise<void> {
  let model;
  try {
    model = await client.models.retrieve(id);
  } catch (err) {
    if (err instanceof Anthropic.NotFoundError) {
      throw new Error(`Model ${id} doesn't exist or isn't available to this organization`);
    }
    throw err;
  }

  if (model.lifecycle === "retired") {
    throw new Error(`Model ${id} is retired`);
  }
  if (model.lifecycle === "deprecated") {
    console.warn(`Model ${id} is deprecated; retirement scheduled for ${model.retires_at ?? "a date not yet set"}`);
  }
  if (!model.capabilities?.structured_outputs.supported) {
    throw new Error(`Model ${id} doesn't support structured outputs`);
  }
  console.log(`${model.display_name}: OK (${model.max_input_tokens} input tokens)`);
}

await checkModel(process.env.TRIAGE_MODEL ?? "claude-opus-5-6");
```

A typical result:

```
Claude Opus 5.6: OK (1000000 input tokens)
```

A misspelled or unavailable model returns a 404, which the SDK raises as `Anthropic.NotFoundError` ([Errors, rate limits and retries](info:api-errors)). The API returns the same 404 whether a model doesn't exist or your organization can't use it, so the message covers both.

`retires_at` is the scheduled retirement date and can be `null` when none is set yet, hence the fallback text.

The check costs one cheap API call at startup and turns a configuration mistake into an immediate, obvious failure. The same idea works for any dependency your service can't run without.
