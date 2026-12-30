importance: 4

---

# Split a backfill into batches

Next year's backfill is 180,000 tickets, and the classifier's system prompt, repeated in every request, is long. One batch holds at most 100,000 requests or 256 MB.

Write `chunk.ts` exporting `chunkRequests(requests, maxRequests?, maxBytes?)`. It takes an array of batch requests and returns an array of arrays, each small enough for one batch:

- No group has more than `maxRequests` requests (default 100,000).
- No group's requests, serialized as JSON, add up to more than `maxBytes` (default: a little under 256 MB, to leave room for the rest of the request body).
- Requests keep their order.
- A single request that is too large on its own is an error, not an empty group.

Test it with `node:test`, using small limits so the tests run instantly.
