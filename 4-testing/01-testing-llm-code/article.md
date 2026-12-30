# Testing code that calls an LLM

An LLM feature is mostly ordinary code: a function that builds a prompt, a call through the SDK, a parser that turns the reply into a typed value, and the business logic that acts on it. The model in the middle is the only part that's unpredictable. Everything around it can, and should, be tested like any other code: fast, offline, and on every commit.

This article shows how to unit-test that code with Node's built-in test runner, how to fake the model without a mocking library, how to record real responses and replay them, and where unit tests stop and [evals](info:first-eval) take over.

## What to test, and with what

Two questions get mixed up when people talk about "testing AI":

1. **Does my code work?** Does the prompt contain the ticket? Does the parser reject `"refunds"`? Does a cut-off answer raise an error instead of reaching the database? These have one right answer, so they're **unit tests**: deterministic, free, and run in milliseconds.
2. **Is the model good enough at the task?** Does it put the double-charge email in `billing` 95% of the time? That's a statistical question about model behavior. It needs many examples, real model calls and a score, so it's an **eval**.

| | Unit tests | Evals |
|---|---|---|
| Checks | Your code around the model | The model's answers on your task |
| Model | Faked or replayed | Real |
| Result | Pass or fail | A score, e.g. 92% |
| Speed and cost | Milliseconds, free | Minutes, costs tokens |
| Runs | Every commit | On prompt or model changes, and nightly |

This article is about the first column. Most bugs in LLM features are in the first column too: a missing `stop_reason` check, a parser that accepts anything, a prompt template that drops a field.

## The code under test

Here is a small classifier for Larkspur's support tickets, written to be testable. The prompt and the parser are separate, pure functions, and the function that calls the model takes the client as a parameter instead of creating it.

```ts
// triage.ts
import Anthropic from "@anthropic-ai/sdk";

export type Ticket = { id: string; from: string; subject: string; body: string; receivedAt: string };

export const CATEGORIES = ["shipping", "returns", "billing", "other"] as const;
export type Category = (typeof CATEGORIES)[number];

const MODEL = "claude-opus-5-6";

export function buildPrompt(ticket: Ticket): string {
  return `Classify this support email into exactly one category: ${CATEGORIES.join(", ")}.
Reply with the category name only, in lowercase.

<email>
Subject: ${ticket.subject}

${ticket.body}
</email>`;
}

export function parseCategory(text: string): Category {
  const answer = text.trim().toLowerCase();
  const match = CATEGORIES.find((c) => c === answer);
  if (!match) {
    throw new Error(`Unexpected category: ${JSON.stringify(text)}`);
  }
  return match;
}

export async function classifyTicket(client: Anthropic, ticket: Ticket): Promise<Category> {
  const response = await client.messages.create({
    model: MODEL,
    max_tokens: 1000,
    messages: [{ role: "user", content: buildPrompt(ticket) }],
  });

  if (response.stop_reason !== "end_turn") {
    throw new Error(`Unexpected stop_reason: ${response.stop_reason}`);
  }

  const text = response.content
    .filter((block) => block.type === "text")
    .map((block) => block.text)
    .join("");

  return parseCategory(text);
}
```

Passing the client in as a parameter, instead of creating it inside, is called dependency injection. It costs nothing in production (`classifyTicket(new Anthropic(), ticket)`) and makes the function easy to test.

## node:test in two minutes

Node ships a test runner, so there's nothing to install. A test file imports `test` and an assertion module:

```ts
// triage.test.ts
import { test } from "node:test";
import assert from "node:assert/strict";
import { buildPrompt, parseCategory, type Ticket } from "./triage.ts";

const ticket: Ticket = {
  id: "T-5512",
  from: "maya.chen@example.com",
  subject: "Charged twice",
  body: "I was charged twice for order A-10871. Please refund the extra charge.",
  receivedAt: "2026-11-03T09:12:00Z",
};

test("parseCategory tolerates case and whitespace", () => {
  assert.equal(parseCategory("  Billing\n"), "billing");
});

test("parseCategory rejects anything outside the list", () => {
  assert.throws(() => parseCategory("refunds"), /Unexpected category/);
});

test("buildPrompt puts the email inside tags", () => {
  const prompt = buildPrompt(ticket);
  assert.match(prompt, /<email>[\s\S]*charged twice[\s\S]*<\/email>/);
});
```

Run every `*.test.ts` file in the project:

```bash
node --test
```

```
✔ parseCategory tolerates case and whitespace (0.03ms)
✔ parseCategory rejects anything outside the list (0.12ms)
✔ buildPrompt puts the email inside tags (0.07ms)
ℹ tests 3
ℹ pass 3
ℹ fail 0
```

`test(...)` declares one test, `assert.equal` and `assert.deepEqual` compare values, and `assert.rejects` checks that an async function throws. `describe`, `before` and `after` exist too when you want grouping and setup.

These pure-function tests are the cheapest ones you'll ever write, and they catch real bugs. `parseCategory` is where a model's `"Billing."` or `"refund"` gets stopped before it becomes a queue name.

## Faking the model with a fake fetch

To test `classifyTicket` itself, you need the SDK to return a response without calling the API. You could replace `client.messages.create` with a stub, but the SDK's `Message` type has many required fields, and a stub skips the SDK's real behavior: parsing, error classes and retries.

A better seam is HTTP. The client accepts a custom `fetch` function, so you can give it a **real** client whose network layer returns canned JSON:

```ts
// fake-client.ts
import Anthropic from "@anthropic-ai/sdk";

type FakeReply = { status?: number; body: unknown; headers?: Record<string, string> };

// A real Anthropic client whose HTTP layer returns canned replies, in order.
export function fakeClient(replies: FakeReply[], options: { maxRetries?: number } = {}) {
  const requests: unknown[] = [];

  const fetch = async (_url: string | URL | Request, init?: RequestInit): Promise<Response> => {
    requests.push(JSON.parse(String(init?.body)));
    const reply = replies.shift();
    if (!reply) {
      throw new Error("fakeClient: no more replies");
    }
    return new Response(JSON.stringify(reply.body), {
      status: reply.status ?? 200,
      headers: { "content-type": "application/json", ...reply.headers },
    });
  };

  const client = new Anthropic({ apiKey: "test-key", fetch, maxRetries: options.maxRetries ?? 0 });
  return { client, requests };
}

// The JSON body of a Messages API response with one text block.
export function textMessage(text: string, stopReason = "end_turn") {
  return {
    id: "msg_test",
    type: "message",
    role: "assistant",
    model: "claude-opus-5-6",
    content: [{ type: "text", text }],
    stop_reason: stopReason,
    stop_sequence: null,
    usage: { input_tokens: 80, output_tokens: 2 },
  };
}
```

`requests` records every request body the SDK sent, so tests can check what your code asked for, not only what it did with the answer. `maxRetries` defaults to `0` here so that error tests don't sit through retry delays.

Now the tests that matter most, the unhappy paths:

```ts
import Anthropic from "@anthropic-ai/sdk";
import { classifyTicket } from "./triage.ts";
import { fakeClient, textMessage } from "./fake-client.ts";

test("classifyTicket returns the model's category", async () => {
  const { client, requests } = fakeClient([{ body: textMessage("billing") }]);

  assert.equal(await classifyTicket(client, ticket), "billing");

  assert.equal(requests.length, 1);
  const sent = requests[0] as Anthropic.MessageCreateParams;
  assert.equal(sent.model, "claude-opus-5-6");
});

test("classifyTicket fails on a cut-off answer", async () => {
  const { client } = fakeClient([{ body: textMessage("bil", "max_tokens") }]);

  await assert.rejects(classifyTicket(client, ticket), /max_tokens/);
});

test("classifyTicket surfaces a 400 as BadRequestError", async () => {
  const { client } = fakeClient([{
    status: 400,
    body: { type: "error", error: { type: "invalid_request_error", message: "max_tokens: too large" } },
  }]);

  await assert.rejects(classifyTicket(client, ticket), Anthropic.BadRequestError);
});
```

The third test shows why faking at the HTTP level pays off: the SDK turned a 400 response into its real `BadRequestError` class, exactly as it would in production. A hand-written stub would have to imitate that, and might imitate it wrong. The same technique lets you test how your code behaves on a 429 or a 529; see [Errors, rate limits and retries](info:api-errors) for what those mean.

```warn header="Never let unit tests reach the real API"
A test that quietly calls the API costs money, fails when the network is down, gives different answers on each run, and needs a key in CI. The fake client above sets `apiKey: "test-key"`, so a test that slips past the fake gets a 401 instead of a bill. Keep real calls in evals, which you run on purpose.
```

## Record and replay

Handwritten fixtures are fine for edge cases, but for the happy path it's useful to test against a **real** response: the exact shape the API returns today, thinking blocks and all. The pattern, borrowed from HTTP testing libraries, is record/replay:

- In **record** mode, requests go to the real API and each response is saved to a file named after a hash of the request.
- In **replay** mode, the same request reads the saved file. No network, no key.

```ts
// cassette.ts
import { createHash } from "node:crypto";
import { existsSync, mkdirSync, readFileSync, writeFileSync } from "node:fs";
import path from "node:path";

// RECORD=1 node --test   -> calls the API and saves fixtures
// node --test            -> replays fixtures, fails if one is missing
export function cassetteFetch(dir: string) {
  const record = process.env.RECORD === "1";

  return async (url: string | URL | Request, init?: RequestInit): Promise<Response> => {
    const body = String(init?.body ?? "");
    const key = createHash("sha256").update(body).digest("hex").slice(0, 16);
    const file = path.join(dir, `${key}.json`);

    if (!record) {
      if (!existsSync(file)) {
        throw new Error(`No fixture ${file}. Run with RECORD=1 to create it.`);
      }
      const saved = JSON.parse(readFileSync(file, "utf8"));
      return new Response(JSON.stringify(saved.body), {
        status: saved.status,
        headers: { "content-type": "application/json" },
      });
    }

    const response = await fetch(url, init);
    const saved = { request: JSON.parse(body), status: response.status, body: await response.clone().json() };
    mkdirSync(dir, { recursive: true });
    writeFileSync(file, JSON.stringify(saved, null, 2));
    return response;
  };
}
```

The test uses a client built on it:

```ts
// replay.test.ts
import path from "node:path";

const client = new Anthropic({
  apiKey: process.env.RECORD === "1" ? undefined : "replay",
  maxRetries: 0,
  fetch: cassetteFetch(path.join(import.meta.dirname, "fixtures")),
});

test("double charge is billing (recorded)", async () => {
  assert.equal(await classifyTicket(client, ticket), "billing");
});
```

Run `RECORD=1 node --test replay.test.ts` once with credentials, review the saved JSON, and commit the `fixtures/` folder. From then on, `node --test` replays it.

Because the file name is a hash of the request, any change to the prompt, the model or `max_tokens` produces a new hash, and the test fails with "No fixture". That's a feature: a prompt change is a behavior change, and you should look at the new response before accepting it. (In replay mode the error reaches your test wrapped in the SDK's `APIConnectionError`, with the "No fixture" message as its cause.)

```warn header="A replayed response is not a passing eval"
Replay proves your code handles *that one* response. It says nothing about whether the model would give the same answer again, or a good answer to the next ticket. When you re-record after a prompt change, also run your [eval set](info:first-eval).
```

Treat fixtures like any other test data: they contain whatever was in the prompt, so record them with made-up customers, never production tickets.

## Testing schemas

When you use [structured outputs](info:schemas), the schema is code, and it deserves its own tests. Check that it accepts the outputs you want and rejects the ones you don't:

```ts
import { z } from "zod";

const Triage = z.object({
  category: z.enum(["shipping", "returns", "billing", "other"]),
  urgency: z.enum(["low", "normal", "high"]),
  orderId: z.string().regex(/^A-\d{5}$/).nullable(),
});

test("rejects an order ID in the wrong format", () => {
  const result = Triage.safeParse({ category: "returns", urgency: "high", orderId: "10234" });
  assert.ok(!result.success);
});

test("rejects a category outside the list", () => {
  const result = Triage.safeParse({ category: "refund", urgency: "low", orderId: null });
  assert.ok(!result.success);
});
```

These tests document the contract between the model and the rest of your system. When someone loosens the regex "just to make it pass", a test fails and the change gets a second look.

## What else is worth a unit test

Beyond the prompt, the parser and the error paths, look for logic that decides what happens *after* the model answers. In an agent that's most of the risk:

- **Tool handlers.** `issue_refund` is an ordinary function. Test it like one: amount limits, the $100 approval rule, idempotency keys ([Idempotency](info:idempotency)).
- **The tool loop.** Feed the loop a scripted sequence of fake responses (`tool_use`, then `end_turn`) and assert which tools ran and with what input. Test the maximum-turns guard from [Stopping conditions](info:stopping-conditions) with a fake that never stops asking for tools.
- **Routing and permissions.** Given a category and an order total, does the ticket go to the right queue? Is a write tool unavailable to a read-only agent?
- **Context building.** Does history trimming keep the system prompt and drop the oldest turns ([Keeping context small](info:small-context))?

None of these needs a real model. If a piece of logic can only be tested with a real model, that's often a sign it should be moved out of the prompt and into code.

## Where evals take over

Unit tests stop at the model's boundary. They can't tell you that a prompt change made the classifier worse at telling `returns` from `shipping`. For that you need a set of labeled examples, real model calls, and a score you track over time: [A first eval](info:first-eval) builds one, and [Regression testing](info:regression-testing) runs it in CI next to these tests.

A healthy project has both: hundreds of fast unit tests that run on every save, and an eval suite that runs when prompts, models or tools change.

## Summary

- Separate what's deterministic (prompt building, parsing, tool handlers, routing) from what isn't (the model's answer), and unit-test the deterministic parts with `node:test`.
- Pass the client into functions that call the model, so tests can hand in a fake.
- Fake at the HTTP level with the client's `fetch` option: you get the SDK's real parsing, error classes and retries, with no network.
- Test the unhappy paths: `max_tokens`, `refusal`, thinking blocks before text, 400s and 429s.
- Record/replay gives realistic fixtures; a changed prompt changes the hash and forces a fresh look.
- Unit tests prove the plumbing works; evals measure whether the model is good enough. You need both.
