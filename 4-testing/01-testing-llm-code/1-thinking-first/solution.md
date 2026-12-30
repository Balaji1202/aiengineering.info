```ts
// thinking.test.ts
import { test } from "node:test";
import assert from "node:assert/strict";
import { classifyTicket, type Ticket } from "./triage.ts";
import { fakeClient, textMessage } from "./fake-client.ts";

const ticket: Ticket = {
  id: "T-5520",
  from: "lee.park@example.com",
  subject: "Wrong color",
  body: "The rug in order A-10455 is blue, but I ordered green. I'd like to send it back.",
  receivedAt: "2026-11-04T08:30:00Z",
};

test("finds the text block after a thinking block", async () => {
  const reply = {
    ...textMessage("returns"),
    content: [
      { type: "thinking", thinking: "", signature: "sig_test" },
      { type: "text", text: "returns" },
    ],
  };

  const { client } = fakeClient([{ body: reply }]);

  assert.equal(await classifyTicket(client, ticket), "returns");
});

test("fails on a refusal", async () => {
  const { client } = fakeClient([{ body: textMessage("", "refusal") }]);

  await assert.rejects(classifyTicket(client, ticket), /refusal/);
});
```

```
✔ finds the text block after a thinking block
✔ fails on a refusal
```

Both pass with the article's `classifyTicket`, because it filters blocks by type and checks `stop_reason` first. Try breaking it on purpose: change the extraction to read `response.content[0]` and the first test fails. That's the point of the test: it pins down a behavior that's easy to lose in a refactor.

The thinking block's text is empty because current models omit thinking text unless you ask for a summary ([Thinking and effort](info:thinking-and-effort)). The fixture copies that.
