Measure each request the way it will be sent, as JSON bytes, and start a new group when adding the next request would cross either limit.

```ts
import type Anthropic from "@anthropic-ai/sdk";

type Request = Anthropic.Messages.BatchCreateParams.Request;

const MAX_REQUESTS = 100_000;
const MAX_BYTES = 256 * 1024 * 1024;

// Splits requests into groups that each fit in one batch. Byte sizes are measured as
// the JSON that will be sent, with a margin for the wrapper around the array.
export function chunkRequests(
  requests: Request[],
  maxRequests = MAX_REQUESTS,
  maxBytes = MAX_BYTES * 0.95,
): Request[][] {
  const chunks: Request[][] = [];
  let current: Request[] = [];
  let bytes = 0;
  for (const request of requests) {
    const size = Buffer.byteLength(JSON.stringify(request)) + 1;   // +1 for the comma
    if (size > maxBytes) throw new Error(`request ${request.custom_id} alone is too large for a batch`);
    if (current.length === maxRequests || bytes + size > maxBytes) {
      chunks.push(current);
      current = [];
      bytes = 0;
    }
    current.push(request);
    bytes += size;
  }
  if (current.length > 0) chunks.push(current);
  return chunks;
}
```

`Buffer.byteLength` counts bytes, not characters: a ticket in Japanese takes about three bytes per character, and `string.length` would undercount it.

The tests, `test/chunk.test.ts`:

```ts
import { test } from "node:test";
import assert from "node:assert/strict";
import { chunkRequests } from "../chunk.ts";

const request = (id: string, text = "Where is my order?") => ({
  custom_id: id,
  params: { model: "claude-opus-5-6", max_tokens: 1000, messages: [{ role: "user" as const, content: text }] },
});

test("splits by count", () => {
  const requests = Array.from({ length: 5 }, (_, i) => request(`T-${i}`));
  assert.deepEqual(chunkRequests(requests, 2).map((c) => c.length), [2, 2, 1]);
});

test("splits by size, keeping order", () => {
  const big = "x".repeat(400);
  const requests = ["T-1", "T-2", "T-3"].map((id) => request(id, big));
  const chunks = chunkRequests(requests, 100, 1_200);
  assert.deepEqual(chunks.map((c) => c.map((r) => r.custom_id)), [["T-1", "T-2"], ["T-3"]]);
});

test("no requests, no batches", () => {
  assert.deepEqual(chunkRequests([]), []);
});

test("a single request over the limit is an error", () => {
  assert.throws(() => chunkRequests([request("T-1", "x".repeat(2_000))], 100, 1_200));
});
```

```
✔ splits by count
✔ splits by size, keeping order
✔ no requests, no batches
✔ a single request over the limit is an error
ℹ tests 4
ℹ pass 4
```

Each group becomes its own batch, with its own ID in the job record. Because results are keyed by ticket ID, it doesn't matter which batch a ticket was in.
