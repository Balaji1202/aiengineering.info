# Deploying LLM applications

An LLM feature is deployed like any other backend service: a container or a function, some configuration, a database. But it has a few properties that ordinary services don't: requests that take minutes instead of milliseconds, responses that arrive as a stream, a third-party rate limit shared by all your users, and an API credential that can spend real money. Each of these breaks a default somewhere in a typical deployment.

This article walks through those four, using Larkspur's support tools as the example. It assumes you've read Part 1; for the deeper patterns it links to Part 2.

## Long requests and where they run

A single model call can take anything from under a second to several minutes, depending on the model, the [effort](info:thinking-and-effort) level and how much it writes. An agent that makes ten calls and runs tools in between can run for much longer. Now look at the timeouts between your user and the model:

```
browser ──► CDN / load balancer ──► your service ──► SDK ──► Claude API
  (tab may close)   (idle timeout)    (platform limit)   (SDK timeout)
```

Every hop has a limit, and the shortest one wins:

- **Serverless platforms** cap how long a function may run. Limits vary by platform and plan, from seconds to some minutes.
- **Load balancers and proxies** close connections that send no data for a while, often 60 seconds by default.
- **The SDK** has a request timeout (10 minutes by default, set in milliseconds with `new Anthropic({ timeout })`) and retries timed-out requests, so a single slow call can take longer than the timeout in the worst case. Streams have their own idle timeout.
- **Users** close tabs.

Two patterns cover almost every case.

**Stream for interactive features.** When a person is waiting (a support agent asks for a draft reply), [stream](info:streaming) the response. Tokens start flowing within seconds, which keeps every proxy on the path happy and lets the user read while the model writes. The next section shows how to stream through your own server.

**Queue everything else.** When nobody is watching (triaging the overnight inbox, running the returns agent), don't do the work inside an HTTP request at all. Accept the request, store a job, return `202 Accepted` with a job ID, and let a worker process run it:

```
POST /tickets/T-5512/triage ──► insert job (status: queued) ──► 202 { jobId }
                                          │
                                 worker picks up job ──► model calls, tools ──► status: done
                                          │
GET /jobs/:jobId ◄────────────── status, result
```

The worker can run for as long as the task needs, retry failed steps, and survive a deploy, because the job's state is in a database, not in a request's memory. [Long-running tasks](info:long-running-tasks) builds this, and [Resuming after a crash](info:resume) shows how a worker picks up where a crashed one stopped. For large offline jobs that don't need an answer quickly, the [Message Batches API](info:long-running-tasks) processes requests asynchronously at a lower price.

```warn header="Don't fight the platform's timeout"
If your agent sometimes takes longer than your serverless function is allowed to run, raising the limit only moves the cliff. Move the work to a worker that isn't bound to a request.
```

## Streaming through your own server

Browsers shouldn't call the Claude API directly: that would expose your credential. So a streamed reply goes through your server, which forwards tokens to the browser as **server-sent events (SSE)**. This is where deployments most often break: a proxy that buffers the response turns a smooth stream into one big chunk at the end, or closes a quiet connection halfway through.

Here's a minimal endpoint with Node's built-in `http` module:

```ts
import http from "node:http";
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();
const MODEL = process.env.LARKSPUR_MODEL ?? "claude-opus-5-6";

const server = http.createServer(async (req, res) => {
  if (req.method !== "POST" || req.url !== "/draft-reply") {
    res.writeHead(404).end();
    return;
  }

  let body = "";
  for await (const chunk of req) {
    body += chunk;
  }
  const { ticketText } = JSON.parse(body) as { ticketText: string };

  res.writeHead(200, {
    "content-type": "text/event-stream",
    "cache-control": "no-cache, no-transform",
    "x-accel-buffering": "no",          // ask nginx-style proxies not to buffer
  });

  const stream = client.messages.stream({
    model: MODEL,
    max_tokens: 2000,
    messages: [{ role: "user", content: `Draft a short, friendly reply to this support email:\n\n${ticketText}` }],
  });

  // A comment line every 15 s keeps idle proxies from closing the connection.
  const heartbeat = setInterval(() => res.write(": ping\n\n"), 15_000);

  // If the browser goes away, stop generating (and paying for) tokens.
  res.on("close", () => stream.abort());

  try {
    for await (const event of stream) {
      if (event.type === "content_block_delta" && event.delta.type === "text_delta") {
        res.write(`data: ${JSON.stringify({ text: event.delta.text })}\n\n`);
      }
    }
    res.write("event: done\ndata: {}\n\n");
  } catch (error) {
    if (!res.writableEnded) {
      res.write(`event: error\ndata: ${JSON.stringify({ message: "Generation failed" })}\n\n`);
    }
    console.error(error);
  } finally {
    clearInterval(heartbeat);
    res.end();
  }
});

server.listen(3000, "127.0.0.1");
```

Calling it with `curl -N -X POST localhost:3000/draft-reply -d '{"ticketText": "..."}'` prints events as they arrive:

```
data: {"text":"Hi Maya, "}

data: {"text":"sorry about "}

data: {"text":"the table!"}

event: done
data: {}
```

(A typical result, shortened.) The details that matter in production:

- **Disable buffering.** `x-accel-buffering: no` tells nginx-style proxies to pass data through; `no-transform` asks intermediaries not to compress or rewrite it. Response compression middleware is another common culprit: exclude `text/event-stream` from it. Check your CDN or load balancer's documentation for its own streaming settings.
- **Heartbeats.** Lines starting with `:` are SSE comments: clients ignore them, but they reset idle timers on every proxy along the way. They matter most when the model is thinking before it writes.
- **Abort on disconnect.** When the user closes the tab, `stream.abort()` stops the request to the API, so you stop generating tokens nobody will read.
- **Errors mid-stream.** Once you've sent a `200` header, you can't change the status code. Send an `error` event the client understands, and log the details on the server, not in the browser.
- **Don't trust the request body.** A real endpoint validates input size and authenticates the user before spending tokens on them.

## Secrets management

The API credential is the most valuable secret in an LLM application: anyone who has it can run up your bill and see whatever your workspace can see.

- **Use the platform's secret store.** Cloud secret managers, Kubernetes secrets or your CI's encrypted variables inject `ANTHROPIC_API_KEY` into the environment at runtime. The `.env` file from [Project setup](info:setup) is for your laptop only; never bake it into an image or commit it.
- **One key per environment, at least.** Separate keys for development, staging and production, ideally in separate Console **workspaces**, each with its own spend limit. A runaway test loop then can't exhaust production's budget, and you can revoke one key without an outage elsewhere.
- **Rotate and revoke.** Know how you'd replace a key in production without downtime, and do it once before you need to. If a key leaks, revoke it first and investigate second.
- **Prefer short-lived credentials where you can.** Besides API keys, the Claude API supports workload identity federation, which lets a workload exchange its cloud identity for short-lived credentials instead of storing a long-lived key. See the [authentication docs](https://platform.claude.com/docs/en/manage-claude/authentication).
- **Keep it out of logs.** Don't log request headers or the client configuration. The same goes for MCP servers and tools that hold their own credentials ([Least privilege](info:least-privilege)).

Configuration that isn't secret belongs in the environment too: the model ID, timeouts and per-tenant limits. Switching models after an eval should be a config change, not a code change.

## Rate limits and per-tenant budgets

Your organization has rate limits on the Claude API: requests per minute and tokens per minute, per model, depending on your usage tier. Those limits are **shared by everything that uses the organization's credentials**. If Larkspur sells its support tooling to several brands (tenants), one tenant importing a backlog of 50,000 tickets can consume the whole limit, and every other tenant starts getting `429` errors.

The SDK retries 429s, but retries don't create capacity ([Errors, rate limits and retries](info:api-errors)). The fix is to share capacity deliberately, in your own code: give each tenant a budget, and refuse or queue work that would exceed it.

```ts
// A per-tenant token budget: each tenant may use up to `limit` tokens per window.
class TenantBudget {
  private used = new Map<string, number>();
  private windowStart = Date.now();
  private limit: number;
  private windowMs: number;

  constructor(limit: number, windowMs: number) {
    this.limit = limit;
    this.windowMs = windowMs;
  }

  private roll(now: number): void {
    if (now - this.windowStart >= this.windowMs) {
      this.used.clear();
      this.windowStart = now;
    }
  }

  // Call before a request with an estimate; returns false if the tenant is over budget.
  tryReserve(tenant: string, estimatedTokens: number, now = Date.now()): boolean {
    this.roll(now);
    const used = this.used.get(tenant) ?? 0;
    if (used + estimatedTokens > this.limit) {
      return false;
    }
    this.used.set(tenant, used + estimatedTokens);
    return true;
  }

  // Call after the response with the real usage, to correct the estimate.
  settle(tenant: string, estimatedTokens: number, actualTokens: number): void {
    const used = this.used.get(tenant) ?? 0;
    this.used.set(tenant, Math.max(0, used - estimatedTokens + actualTokens));
  }
}

const budget = new TenantBudget(10_000, 60_000);   // 10K tokens per tenant per minute

console.log(budget.tryReserve("larkspur-us", 4_000));   // true
console.log(budget.tryReserve("larkspur-us", 4_000));   // true
console.log(budget.tryReserve("larkspur-us", 4_000));   // false: would exceed 10K
console.log(budget.tryReserve("larkspur-eu", 4_000));   // true: other tenants are unaffected

budget.settle("larkspur-us", 4_000, 1_500);              // the real request was smaller
console.log(budget.tryReserve("larkspur-us", 4_000));   // true: 5,500 + 4,000 fits
```

Reserve an estimate before the call (from [`countTokens`](info:tokens) plus `max_tokens`, or a typical value), then settle with the real `usage` afterward. When a tenant is over budget, interactive requests get a clear "try again shortly" and background jobs simply wait in the queue.

This in-memory version works for a single process. With several instances, keep the counters in a shared store such as Redis or your database. Size the per-tenant limits so that their sum, plus headroom for retries, stays under your organization's limit, and track per-tenant usage on a dashboard ([Cost and latency tracking](info:cost-latency-tracking)). Separate workspaces can also carry their own limits, which helps isolate environments or products from each other.

```smart header="Other providers"
Every hosted model API has organization-level rate limits, and most report remaining capacity in response headers. The same per-tenant budgeting applies. If you call several providers, budget each one separately: their limits and token counts differ.
```

## A deployment checklist

Before an LLM feature goes to production:

- Interactive paths stream, with buffering disabled and heartbeats on; non-interactive work runs in a queue with workers.
- Timeouts are set deliberately at each hop, and the shortest one is longer than a typical request.
- Credentials come from a secret store, differ per environment, and never appear in logs.
- Each environment has its own workspace and spend limit.
- Per-tenant (or per-user) budgets protect the shared rate limit.
- Model IDs and limits are configuration.
- Health checks don't call the model: a probe that spends tokens every ten seconds is a cost, and an outage at the provider shouldn't make your orchestrator restart healthy instances.
- Tracing, logs and cost tracking are in place ([Tracing](info:tracing)), and evals run in CI ([Regression testing](info:regression-testing)).

## Summary

- Model calls take seconds to minutes and agents take longer; the shortest timeout on the path decides what works.
- Stream interactive responses; run everything else in a queue with workers and job status.
- Streaming through your server needs unbuffered SSE, heartbeats, abort on disconnect, and in-stream error events.
- Keep credentials in a secret store, separate per environment and workspace, rotatable, and out of logs.
- Rate limits are shared across all users of a credential: enforce per-tenant budgets in your own code.
