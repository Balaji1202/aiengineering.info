importance: 5

---

# What should we do with this error?

Larkspur's ticket summarizer runs in a background worker. When a model call throws, the worker needs to decide between four actions:

- `"retry-later"`: put the ticket back on the queue;
- `"fix-request"`: log it as a bug in our request and move on;
- `"alert-ops"`: our credentials or permissions are broken, so wake someone up;
- `"rethrow"`: it's not an API error at all.

Write `actionFor(err: unknown)` that returns the right action. Test it without calling the API by constructing errors yourself. The SDK's error classes take `(status, error, message, headers)`, and `APIConnectionError` takes `{ message }`:

```ts
const headers = new Headers();
const samples: [string, unknown][] = [
  ["429", new Anthropic.RateLimitError(429, undefined, "rate limited", headers)],
  ["529", new Anthropic.OverloadedError(529, undefined, "overloaded", headers)],
  ["401", new Anthropic.AuthenticationError(401, undefined, "bad key", headers)],
  ["404", new Anthropic.NotFoundError(404, undefined, "no such model", headers)],
  ["net", new Anthropic.APIConnectionError({ message: "ECONNRESET" })],
  ["bug", new TypeError("Cannot read properties of undefined")],
];

for (const [name, err] of samples) {
  console.log(`${name.padEnd(4)} -> ${actionFor(err)}`);
}
```
