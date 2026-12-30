```ts
import Anthropic from "@anthropic-ai/sdk";

type Action = "retry-later" | "fix-request" | "alert-ops" | "rethrow";

export function actionFor(err: unknown): Action {
  if (err instanceof Anthropic.RateLimitError) return "retry-later";
  if (err instanceof Anthropic.InternalServerError) return "retry-later";   // 5xx, 529
  if (err instanceof Anthropic.APIConnectionError) return "retry-later";
  if (err instanceof Anthropic.AuthenticationError) return "alert-ops";
  if (err instanceof Anthropic.PermissionDeniedError) return "alert-ops";
  if (err instanceof Anthropic.APIError && err.status !== undefined && err.status >= 400 && err.status < 500) {
    return "fix-request";   // 400, 404, 413, ...
  }
  return "rethrow";
}

```

Output with the samples from the task:

```
429  -> retry-later
529  -> retry-later
401  -> alert-ops
404  -> fix-request
net  -> retry-later
bug  -> rethrow
```

The order matters. `OverloadedError` is a subclass of `InternalServerError`, and every class here is a subclass of `APIError`, so the general `4xx` check comes last. If it came first, a 429 would be treated as a broken request.

`APIConnectionError` also covers timeouts (`APIConnectionTimeoutError` is a subclass), which are worth retrying later too.

Constructing errors by hand like this is a useful testing trick in general: you can check your error handling without a network or a key. [Testing LLM code](info:testing-llm-code) uses it with a mocked client.
