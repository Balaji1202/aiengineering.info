```ts
// retry.test.ts
import { test } from "node:test";
import assert from "node:assert/strict";
import { classifyTicket, type Ticket } from "./triage.ts";
import { fakeClient, textMessage } from "./fake-client.ts";

const ticket: Ticket = {
  id: "T-5513",
  from: "sam.ortiz@example.com",
  subject: "Where is my sofa?",
  body: "Order A-10302 was supposed to arrive Monday.",
  receivedAt: "2026-11-03T10:00:00Z",
};

const rateLimited = {
  status: 429,
  headers: { "retry-after-ms": "10" },
  body: { type: "error", error: { type: "rate_limit_error", message: "Rate limited" } },
};

test("a 429 is retried and then succeeds", async () => {
  const { client, requests } = fakeClient(
    [rateLimited, { body: textMessage("shipping") }],
    { maxRetries: 2 },
  );

  assert.equal(await classifyTicket(client, ticket), "shipping");
  assert.equal(requests.length, 2);
});

test("retries stop after maxRetries", async () => {
  const { client, requests } = fakeClient([rateLimited, rateLimited, rateLimited], { maxRetries: 2 });

  await assert.rejects(classifyTicket(client, ticket), { status: 429 });
  assert.equal(requests.length, 3);
});
```

`maxRetries: 2` means one first attempt plus two retries, so three requests in total before the error reaches your code.

The SDK waits between retries, and it honors the server's hint about how long to wait. The fake sends `retry-after-ms: 10`, so each retry waits 10 milliseconds instead of the default backoff, and the whole file runs in well under a second. Without that header the same tests pass but take a couple of seconds.

`assert.rejects` with an object checks properties of the error: `{ status: 429 }` passes for the SDK's `RateLimitError`, whose `status` is `429`.
