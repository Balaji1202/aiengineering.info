# Batch processing

Larkspur changed its ticket categories: "damaged" is now split into "damaged in transit" and "defective". The support lead wants all 40,000 tickets from this year re-classified with the new list, so the reports compare like with like. Nobody is waiting for any single ticket, and the job can finish tomorrow morning.

That's the job the **Message Batches API** is built for. [Cost](info:cost#batch-what-nobody-is-waiting-for) introduced it as a way to halve the bill, and [Long-running tasks](info:long-running-tasks#message-batches-for-offline-work) showed the basic calls. This article turns them into a job you can run in production: one that doesn't pay twice after a crash, waits politely, and ends with every ticket either classified or explained.

## When a batch fits

A batch is a set of independent Messages API requests that the API processes asynchronously. You submit them, come back later, and download the results. It fits when all three of these are true:

- **Nobody is waiting.** Most batches finish within an hour, but the API promises only 24 hours.
- **The requests are independent.** No request needs another request's answer.
- **There are many of them.** Dozens at least; often thousands.

Typical work: nightly summaries, re-classifying old tickets after a prompt change, backfilling a new field, and [eval runs](info:regression-testing), where a few hundred cases go in and nobody watches them one by one.

It doesn't fit an [agent loop](info:agent-loop). Each turn of a tool loop depends on the model's previous answer, so the next request can't exist until the last one has come back. A batch request is a single call. If you need several dependent steps over many items, run them as **rounds**: one batch for step 1 over every item, then one batch for step 2 built from the results.

## What it costs

Every token in a batch costs **50% of the standard price**: input, output, and cache reads and writes alike. The discount stacks with [prompt caching](info:prompt-caching).

For the backfill, assume each request is about 900 input tokens (a 600-token system prompt and a 300-token email) and 150 output tokens, thinking included, at `effort: "low"`. With `claude-opus-5-6` at $4 per million input tokens and $20 per million output tokens:

```text
per ticket:   900 × $4/M + 150 × $20/M  = $0.0066
40,000 tickets, one call each:           $264
40,000 tickets, as a batch:              $132
```

The system prompt is the same in every request, so you can mark it for caching as usual, with the identical `cache_control` block in every request. Requests in a batch run in parallel and in no fixed order, so cache hits are best-effort: the docs report hit rates anywhere from 30% to 98% depending on traffic. A batch can run longer than the default 5-minute cache lifetime, so the docs suggest the 1-hour cache duration for shared context. Treat whatever you get as a bonus, and measure it from `usage`.

## Limits

- Up to **100,000 requests** or **256 MB** per batch, whichever comes first.
- Most batches end within an hour. A batch that hasn't finished after **24 hours** ends anyway, and its unfinished requests come back as `expired`.
- Results stay available for **29 days** after the batch was created.
- Each request takes the same `params` as `messages.create`, with a few exceptions that fail validation: no `stream`, no `speed` (fast mode), no `fallbacks`, no `max_tokens: 0`, and no async tools.
- You aren't billed for requests that come back `errored`, `canceled` or `expired`.

Batches have their own rate limits, separate from your normal Messages limits, so a large backfill doesn't slow down the live triage pipeline. Check the current numbers in the docs before you plan a very large job.

## Build the requests

Each request has a `custom_id` and the `params` you'd pass to `messages.create`. We reuse the `Classification` schema and `classifyPrompt` from [the triage project](info:triage-build), so the backfill classifies exactly as the live pipeline does. `requests.ts`:

```ts
import type Anthropic from "@anthropic-ai/sdk";
import { zodOutputFormat } from "@anthropic-ai/sdk/helpers/zod";
import { classifyPrompt } from "./src/prompts.ts";
import { Classification, type Ticket } from "./src/types.ts";

const MODEL = "claude-opus-5-6";

// One batch request per ticket. The custom_id is how we match results to tickets later.
export function classifyRequest(ticket: Ticket): Anthropic.Messages.BatchCreateParams.Request {
  return {
    custom_id: ticket.id,
    params: {
      model: MODEL,
      max_tokens: 2000,
      system: classifyPrompt.system,
      messages: [{ role: "user", content: classifyPrompt.user(ticket) }],
      output_config: { format: zodOutputFormat(Classification), effort: "low" },
    },
  };
}
```

Structured outputs work in a batch just as in a single call ([Schemas](info:schemas)): Anthropic's structured-outputs docs list batch processing as a compatible feature, and `zodOutputFormat` just fills in `output_config.format` with a JSON schema. The difference is on the way back: there's no `messages.parse` to hand you a typed object, so we'll parse the text ourselves.

Use an ID you already have as `custom_id`, such as the ticket ID. It must be unique within the batch, and it's the only link between a result and the thing it's about.

```warn header="Results come back in any order"
The results file isn't in the order you submitted. Never match results to requests by position: a backfill that does will quietly attach ticket T-5513's category to ticket T-5512. Always key by `custom_id`.
```

## Submit once

Submitting is one call. The part that needs care is what happens if the process dies right after it. `submit.ts`:

```ts
import { existsSync, mkdirSync, readFileSync, writeFileSync } from "node:fs";
import Anthropic from "@anthropic-ai/sdk";
import { classifyRequest } from "./requests.ts";
import type { Ticket } from "./src/types.ts";

const client = new Anthropic();
const JOB_FILE = "out/backfill-job.json";

if (existsSync(JOB_FILE)) {
  const { batchId } = JSON.parse(readFileSync(JOB_FILE, "utf8"));
  console.log(`Already submitted as ${batchId}. Run collect.ts instead.`);
  process.exit(0);
}

const tickets: Ticket[] = JSON.parse(readFileSync("data/tickets-2026.json", "utf8"));
const batch = await client.messages.batches.create({ requests: tickets.map(classifyRequest) });

// Save the ID first: if the process dies after this line, the next run polls instead of paying twice.
mkdirSync("out", { recursive: true });
writeFileSync(JOB_FILE, JSON.stringify({ batchId: batch.id, count: tickets.length }));
console.log(`Submitted ${tickets.length} requests as ${batch.id}, expires ${batch.expires_at}`);
```

A typical run:

```
Submitted 40000 requests as msgbatch_01HkcTjaV5uDC8jWR4ZsDV8d, expires 2026-12-31T02:00:12.483Z
```

This is the same rule as in [Idempotency](info:idempotency): record that the work has started before doing anything else, and check the record before starting again. A second run finds the file and stops. In production the "file" is a row in your jobs table.

There's still a small window: a crash after `create` returns but before the file is written. The worst case is a duplicate batch, which costs money but doesn't corrupt data, because the results are written keyed by ticket ID. If you want to close the window, list recent batches with `client.messages.batches.list()` on startup and look for one created by an earlier run.

## Wait for it

`retrieve` returns the batch's `processing_status`: `in_progress`, `canceling` or `ended`. Poll until it's `ended`, waiting longer between checks as time goes on. `poll.ts`:

```ts
import { setTimeout as sleep } from "node:timers/promises";
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

// Polls until the batch has ended, waiting longer between checks as time goes on.
export async function waitForBatch(batchId: string): Promise<Anthropic.Messages.MessageBatch> {
  let delay = 30_000;
  while (true) {
    const batch = await client.messages.batches.retrieve(batchId);
    if (batch.processing_status === "ended") return batch;
    console.log(`${new Date().toISOString()}  ${batch.processing_status}, ${batch.request_counts.processing} processing`);
    await sleep(delay);
    delay = Math.min(delay * 2, 10 * 60_000);   // 30s, 1m, 2m, 4m, 8m, then every 10m
  }
}
```

A batch takes minutes to hours, so there's no reason to check every second. On a scheduler you don't need a loop at all: run a cron job every ten minutes that calls `retrieve` once and collects the results when the status is `ended`.

`request_counts` has five numbers: `processing`, `succeeded`, `errored`, `canceled` and `expired`. Only `processing` changes while the batch runs. The other four stay at zero until the whole batch has ended, so don't build a progress bar on `succeeded`.

## Collect the results

When the batch has ended, `results` streams one line per request. Each has the `custom_id` and a `result` whose `type` is one of four values, and each needs a different response. `collect.ts`:

```ts
import { readFileSync, writeFileSync } from "node:fs";
import Anthropic from "@anthropic-ai/sdk";
import { waitForBatch } from "./poll.ts";
import { Classification } from "./src/types.ts";

const client = new Anthropic();
const { batchId } = JSON.parse(readFileSync("out/backfill-job.json", "utf8"));

const batch = await waitForBatch(batchId);
console.log("ended:", batch.request_counts);

const classified = new Map<string, Classification>();
const retry: string[] = [];   // worth sending again unchanged
const fix: string[] = [];     // the request itself is wrong: resending won't help
let dollars = 0;

function parse(message: Anthropic.Message): Classification | null {
  const text = message.content.filter((b) => b.type === "text").map((b) => b.text).join("");
  try {
    const result = Classification.safeParse(JSON.parse(text));
    return result.success ? result.data : null;
  } catch {
    return null;
  }
}

for await (const { custom_id: id, result } of await client.messages.batches.results(batchId)) {
  switch (result.type) {
    case "succeeded": {
      const { usage } = result.message;
      dollars += (usage.input_tokens * 4 + usage.output_tokens * 20) / 1_000_000 / 2;   // batch: half price
      const classification = result.message.stop_reason === "end_turn" ? parse(result.message) : null;
      if (classification) classified.set(id, classification);
      else retry.push(id);   // schema_enforcement_failed, max_tokens, or output that doesn't parse
      break;
    }
    case "errored":
      if (result.error.error.type === "invalid_request_error") fix.push(id);
      else retry.push(id);   // overloaded, api_error: transient
      break;
    case "canceled":
    case "expired":
      retry.push(id);        // never ran
      break;
  }
}

writeFileSync("out/classified.jsonl",
  [...classified].map(([ticketId, c]) => JSON.stringify({ ticketId, ...c })).join("\n") + "\n");
writeFileSync("out/retry.json", JSON.stringify(retry));
writeFileSync("out/fix.json", JSON.stringify(fix));
console.log(`classified: ${classified.size}\nretry:      ${retry.length}\nfix:        ${fix.length}`);
console.log(`cost:       $${dollars.toFixed(2)}`);
```

A typical result:

```
ended: { canceled: 0, errored: 16, expired: 18, processing: 0, succeeded: 39966 }
classified: 39962
retry:      31
fix:        7
cost:       $131.71
```

The four result types:

- **`succeeded`** means the API returned a message, not that you got what you wanted. Check `stop_reason` exactly as you would for a single call ([Schemas](info:schemas)). Here 4 of the 39,966 stopped with `schema_enforcement_failed`, so they go on the retry list.
- **`errored`** carries the same error object a single call would throw ([API errors](info:api-errors)). An `invalid_request_error` means the request is malformed: resending it unchanged fails again, so log it and fix the code that built it. Anything else, such as `overloaded_error`, is transient and worth retrying.
- **`expired`** means the 24 hours ran out before the request was processed.
- **`canceled`** means you canceled the batch before this request ran.

Inside a batch, nobody retries for you. A single `messages.create` call retries transient errors automatically; a batch just reports them.

## Resubmit what failed

The retry list becomes a new, much smaller batch, built by the same `classifyRequest` function with the same `custom_id`s:

```ts
import { readFileSync } from "node:fs";
import Anthropic from "@anthropic-ai/sdk";
import { classifyRequest } from "./requests.ts";
import type { Ticket } from "./src/types.ts";

const client = new Anthropic();
const tickets: Ticket[] = JSON.parse(readFileSync("data/tickets-2026.json", "utf8"));
const retry = new Set<string>(JSON.parse(readFileSync("out/retry.json", "utf8")));

const batch = await client.messages.batches.create({
  requests: tickets.filter((t) => retry.has(t.id)).map(classifyRequest),
});
console.log(`Resubmitted ${retry.size} requests as ${batch.id}`);
```

Save this batch ID in the job record too, and collect it the same way, merging into `out/classified.jsonl` by ticket ID. Cap the number of rounds, at two or three: a ticket that has failed three times needs a person, not a fourth round. For a few dozen tickets, normal calls are fine too.

## Cancel a batch

If you spot a bug in the prompt after submitting, cancel rather than wait:

```ts
const batch = await client.messages.batches.cancel(batchId);
console.log(batch.processing_status);   // canceling
```

The status moves to `canceling`, then `ended`. Requests that were already processed still come back as `succeeded` and are still billed; the rest come back as `canceled`. Collect the results as usual, so the tickets that did finish aren't paid for twice.

```smart header="Other providers"
OpenAI's Batch API and Gemini's batch mode work the same way: upload many requests, collect results within 24 hours, pay about half. The design advice here carries over unchanged.
```

## Summary

- Use a batch when nobody is waiting, the requests are independent, and there are many of them. Run multi-step work as rounds, never a tool loop.
- Batches cost 50% of the standard price on every token, and the discount stacks with caching.
- Limits: 100,000 requests or 256 MB per batch, at most 24 hours, results kept for 29 days.
- Use your own ID as `custom_id`, and match results by it, never by position.
- Save the batch ID before polling, and check for it before submitting, so a crash doesn't pay twice.
- Poll with growing delays. Only `processing` changes until the batch ends.
- Sort results: `succeeded` still needs a `stop_reason` check; `invalid_request_error` needs a fix; other errors, `expired` and `canceled` go into a smaller retry batch, with a cap on rounds.
