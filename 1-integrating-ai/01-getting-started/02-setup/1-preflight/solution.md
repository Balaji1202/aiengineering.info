```ts
import Anthropic from "@anthropic-ai/sdk";

const major = Number(process.versions.node.split(".")[0]);
if (major < 24) {
  console.error(`Node ${process.versions.node} is too old: install Node 24 or later.`);
  process.exit(1);
}
console.log(`Node ${process.versions.node}: OK`);

const client = new Anthropic();

try {
  const model = await client.models.retrieve("claude-opus-5-6");
  console.log(`Credentials: OK (${model.display_name} is available)`);
} catch (error) {
  if (error instanceof Anthropic.AuthenticationError) {
    console.error("Credentials were found but rejected. Sign in again or check the key.");
  } else if (error instanceof Anthropic.APIConnectionError) {
    console.error("Could not reach the API. Check your network or proxy.");
  } else if (error instanceof Anthropic.AnthropicError) {
    console.error(`Setup problem: ${error.message}`);
  } else {
    throw error;
  }
  process.exit(1);
}
```

With no credentials at all, it prints:

```
Node 24.11.0: OK
Setup problem: Could not resolve authentication method. Expected one of apiKey, authToken, credentials, config, or profile to be set. ...
```

Retrieving a model's details proves three things at once: the SDK found credentials, the API accepted them, and that model is available to your workspace. It generates no text, so it costs nothing. It doesn't prove the organization has credit: only a real Messages call does that.

The `catch` checks error classes from most specific to least specific. `AuthenticationError` and `APIConnectionError` are both subclasses of `AnthropicError`, so the general case has to come last. Anything that isn't an SDK error is a bug in the script, so it's re-thrown rather than hidden.

Because the script only reports error *messages* and never touches `process.env.ANTHROPIC_API_KEY`, it can't leak the key into a terminal log or a screenshot pasted into a chat.
