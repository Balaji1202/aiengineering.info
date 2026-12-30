# Timeouts and partial failure

An agent task is a chain of slow, remote calls: the model, your order database, a search service, a payments API. Any of them can hang. Without timeouts, one stuck call holds a worker, a database connection and a customer's patience forever, and nobody finds out until the queue backs up.

In this article we put a time limit on every layer, cancel work cleanly with `AbortController`, and deal with the awkward middle state where some steps of a task succeeded and others didn't.

## Three layers of time limits

A Larkspur returns task has three kinds of waits, and each needs its own limit:

| Layer | Example | Typical limit |
|---|---|---|
| One model call | `client.messages.create(...)` | about a minute per attempt for short outputs; longer, or streaming, for long ones |
| One tool call | `get_order`, `search_policy` | a few seconds |
| The whole task | handle ticket T-5512 end to end | minutes, set by your product |

The task deadline is the one teams forget. Each call can be within its own limit while the task as a whole loops for twenty minutes. [Stopping conditions](info:stopping-conditions) covered turn and budget limits; a wall-clock deadline belongs next to them.

## Model calls: the SDK's timeout and retries

The SDK already has a timeout and retries, which [Errors, rate limits and retries](info:api-errors) introduced. Two details matter here:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic({
  timeout: 60_000,   // per attempt, in milliseconds
  maxRetries: 2,     // so up to 3 attempts
});
```

- `timeout` applies to **each attempt**, not to the call. With `maxRetries: 2`, a call can take about three times the timeout, plus the backoff waits between attempts, before it fails.
- The default timeout is 10 minutes. That's sensible for large outputs and far too long for a 30-token classification in a web request. Set it per client, or per request as the second argument: `client.messages.create(params, { timeout: 20_000 })`.

When every attempt times out, the SDK throws `Anthropic.APIConnectionTimeoutError`.

```warn header="Seconds or milliseconds?"
The TypeScript SDK takes timeouts in milliseconds. The Python SDK takes seconds. A `timeout: 60` copied from a Python example gives you a 60 ms timeout, and every call fails.
```

## Cancelling with AbortSignal

A timeout fires on its own schedule. Often you need to cancel for other reasons: the task deadline passed, the customer closed the chat, an operator pressed Stop. JavaScript has one standard mechanism for all of these, the `AbortSignal`:

- `AbortSignal.timeout(ms)` gives a signal that fires after `ms` milliseconds.
- `new AbortController()` gives a signal you fire yourself with `controller.abort()`.
- `AbortSignal.any([a, b])` fires when any of its signals fires.

Pass the signal to the SDK in the request options:

```ts
const MODEL = "claude-opus-5-6";

async function triage(ticketBody: string, signal: AbortSignal) {
  try {
    const response = await client.messages.create(
      {
        model: MODEL,
        max_tokens: 2000,
        messages: [{ role: "user", content: `Classify this ticket:\n\n${ticketBody}` }],
      },
      { signal },
    );
    return { ok: true as const, response };
  } catch (err) {
    if (err instanceof Anthropic.APIUserAbortError) {
      return { ok: false as const, reason: "cancelled" };     // our signal fired
    }
    if (err instanceof Anthropic.APIConnectionTimeoutError) {
      return { ok: false as const, reason: "timed out" };     // every attempt timed out
    }
    throw err;
  }
}

// One deadline for the whole task, plus a way to cancel it by hand.
const controller = new AbortController();
const signal = AbortSignal.any([controller.signal, AbortSignal.timeout(90_000)]);

const result = await triage("My sofa arrived with a torn cushion. Order A-10234.", signal);
```

When the signal fires, the SDK stops the HTTP request and throws `APIUserAbortError`. It doesn't retry an aborted request: you asked it to stop.

In a web server, connect the controller to the client's connection, for example `req.on("close", () => controller.abort())`, so that a customer who leaves doesn't keep a model call running.

## Tool calls: give every tool a signal

Your tools are your code, so the SDK can't time them out for you. The pattern is the same: every tool function takes an `AbortSignal` and passes it on to whatever it awaits. `fetch`, `node:timers/promises`, most database drivers and the SDK itself all accept one.

Here are two stub tools for the returns agent. `search_policy` is slow today:

```ts
import type Anthropic from "@anthropic-ai/sdk";
import { setTimeout as sleep } from "node:timers/promises";

async function getOrder(input: { orderId: string }, signal: AbortSignal) {
  await sleep(100, undefined, { signal });
  return { id: input.orderId, status: "delivered", total: 249 };
}

async function searchPolicy(input: { query: string }, signal: AbortSignal) {
  await sleep(10_000, undefined, { signal });   // a slow search service
  return [{ text: "Returns are accepted within 30 days of delivery." }];
}

type ToolUse = { id: string; name: string; input: Record<string, string> };

const tools: Record<string, (input: any, signal: AbortSignal) => Promise<unknown>> = {
  get_order: getOrder,
  search_policy: searchPolicy,
};
```

The runner combines the tool's own timeout with the task's deadline, and turns a timeout into a `tool_result` with `is_error: true`, as in [The tool loop](info:tool-loop):

```ts
const TOOL_TIMEOUT_MS = 2_000;

async function runTool(call: ToolUse, taskSignal: AbortSignal): Promise<Anthropic.ToolResultBlockParam> {
  // Stop on whichever comes first: the tool's own timeout or the whole task's deadline.
  const signal = AbortSignal.any([taskSignal, AbortSignal.timeout(TOOL_TIMEOUT_MS)]);
  try {
    const result = await tools[call.name](call.input, signal);
    return { type: "tool_result", tool_use_id: call.id, content: JSON.stringify(result) };
  } catch (err) {
    if (taskSignal.aborted) throw err;   // the whole task is over: stop the loop
    const reason = signal.aborted
      ? `timed out after ${TOOL_TIMEOUT_MS} ms`
      : `failed: ${(err as Error).message}`;
    return {
      type: "tool_result",
      tool_use_id: call.id,
      is_error: true,
      content: `${call.name} ${reason}. The other tools' results are still valid.`,
    };
  }
}

const taskSignal = AbortSignal.timeout(5 * 60_000);   // deadline for the whole task

// Two tool calls the model asked for in one response.
const calls: ToolUse[] = [
  { id: "toolu_01", name: "get_order", input: { orderId: "A-10234" } },
  { id: "toolu_02", name: "search_policy", input: { query: "cracked leg on delivery" } },
];

const started = Date.now();
const results = await Promise.all(calls.map((call) => runTool(call, taskSignal)));
console.log(results);
console.log(`took ${Math.round((Date.now() - started) / 1000)} s`);
```

Run it with `node tools.ts`:

```
[
  {
    type: 'tool_result',
    tool_use_id: 'toolu_01',
    content: '{"id":"A-10234","status":"delivered","total":249}'
  },
  {
    type: 'tool_result',
    tool_use_id: 'toolu_02',
    is_error: true,
    content: "search_policy timed out after 2000 ms. The other tools' results are still valid."
  }
]
took 2 s
```

The task waited 2 seconds, not 10, and the model still gets the order. It can retry the search, answer from what it has, or tell the customer it will follow up. A tool timeout is information for the model, not a crash.

Notice the one case that does throw: when the task deadline has passed, there's no point telling the model about it. The loop stops, and the task is marked as timed out in your own records (see [Checkpoints](info:checkpoints)).

## Partial failure

In a multi-step task, failure is rarely all or nothing. Halfway through a return, the label was created, the refund call failed, and the email wasn't sent. The task is now in a state that no single step put it in.

Handle it in three steps.

**1. Know which steps completed.** Record each side effect in your task state as it happens, not at the end. If the process dies, the record is the only way to know that a label exists. [Checkpoints](info:checkpoints) and [Resuming after a crash](info:resume) build this.

**2. Sort the failure.** Each failed step lands in one of three buckets:

| The step... | Example | What to do |
|---|---|---|
| failed and had no effect | `get_order` returned 503 | Retry, or tell the model with `is_error` |
| failed for good | the order doesn't exist | Tell the model; it may ask the customer |
| has an **unknown** outcome | `issue_refund` timed out | Find out before you do anything else |

**3. Decide where the task goes from here**: continue without the step, undo the steps that completed ([Compensation](info:compensation)), or hand the task to a person ([Escalation](info:escalation)).

### The unknown outcome

The third bucket is the dangerous one. A timeout only means *you* stopped waiting. The payments service may have received the request and issued the refund a second after you gave up. Aborting the `fetch` doesn't undo work on the other side.

```warn header="Never treat a timed-out write as failed"
If you report "refund failed" and let the model retry, the customer can be refunded twice. After a timeout on a side-effecting call, check the outcome (look the operation up by its idempotency key) or mark it as unknown for a person to check. [Idempotency](info:idempotency) shows how to make retries of such calls safe.
```

Reads are different: a timed-out `get_order` changed nothing, so retrying it is always safe. This is one more reason to keep read tools and write tools separate, which we'll come back to in [Least privilege](info:least-privilege).

## Summary

- Set limits at three layers: each model call, each tool call, and the whole task.
- The SDK's `timeout` is per attempt, in milliseconds; with retries, a call can take several times longer.
- Use `AbortSignal` for cancellation: `AbortSignal.timeout`, `AbortController` and `AbortSignal.any`. Pass the signal to the SDK and into every tool.
- A tool that times out returns `is_error: true` so the model can adapt; a passed task deadline stops the loop.
- In partial failure, know which steps completed, sort each failure, and decide whether to continue, undo or escalate.
- A timed-out write has an unknown outcome. Check before retrying.
