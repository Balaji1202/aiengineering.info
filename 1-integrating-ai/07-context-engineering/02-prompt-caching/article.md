# Prompt caching

Look at the requests an assistant sends over a day. The tool definitions are the same every time. The system prompt is the same every time. In a conversation, each request repeats the whole history before adding one new message. Most of every request is something the API has already processed, minutes earlier.

**Prompt caching** lets the API reuse that work. The repeated beginning of a request is stored after the first time, and later requests that start the same way read it from the cache: faster, and at a fraction of the input price. For agents and for pipelines that share a long prompt, it's often the single biggest cost saving available, and it takes only a few lines of code. It also takes some care, because it's easy to break without noticing.

## The one rule: it's a prefix match

The API renders every request in a fixed order:

```
tools  ->  system  ->  messages
```

A cache entry stores the processed request **up to a point you mark**, called a breakpoint. A later request can use that entry only if everything up to the breakpoint is **byte-for-byte identical**. One different character anywhere before the breakpoint, and everything after it is a miss.

So the whole technique is: put what never changes at the start, what changes rarely in the middle, what changes every time at the end, and mark the boundary.

## Caching a shared prompt

Larkspur's triage step sends every ticket with the same instructions and the full policy handbook, several thousand tokens that never change. Only the ticket at the end is different. Mark the end of the shared part with `cache_control`:

```ts
import Anthropic from "@anthropic-ai/sdk";
import { readFileSync } from "node:fs";

const client = new Anthropic();

// The full policy handbook: several thousand tokens, the same for every ticket
const handbook = readFileSync("policy-handbook.md", "utf8");

const instructions = `You triage support tickets for Larkspur Home.
Use the policy handbook below to decide which queue a ticket belongs in.

<handbook>
${handbook}
</handbook>`;

export async function triage(ticket: string) {
  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 2000,
    system: [
      { type: "text", text: instructions, cache_control: { type: "ephemeral" } },
    ],
    messages: [
      { role: "user", content: `<ticket>\n${ticket}\n</ticket>\n\nWhich queue, and why?` },
    ],
  });

  const { input_tokens, cache_creation_input_tokens, cache_read_input_tokens } = response.usage;
  console.log({ input_tokens, cache_creation_input_tokens, cache_read_input_tokens });
  return response;
}

await triage("My order A-10234 arrived with a cracked leg.");
await triage("I was charged twice for order A-10871.");
```

To put `cache_control` on the system prompt, pass `system` as an array of text blocks instead of a string. The breakpoint caches everything up to and including that block: here, the tools (none) and the system prompt.

A typical result:

```
{ input_tokens: 31, cache_creation_input_tokens: 6214, cache_read_input_tokens: 0 }
{ input_tokens: 29, cache_creation_input_tokens: 0, cache_read_input_tokens: 6214 }
```

The first call **writes** the cache: 6,214 tokens processed and stored. The second **reads** them back and processes only the 29 new tokens of the ticket at full price.

## Reading the usage fields

Three fields tell you what happened:

| Field | Meaning | Price |
|---|---|---|
| `cache_creation_input_tokens` | Written to the cache this request | More than normal input (1.25× for the default 5-minute cache) |
| `cache_read_input_tokens` | Read from the cache | A small fraction of normal input (0.1×, or 0.05× on Opus 5.6 and Sonnet 5.6) |
| `input_tokens` | Processed normally, after the last breakpoint | Normal input price |

Multipliers change with pricing, so check the [pricing page](https://platform.claude.com/docs/en/about-claude/pricing) for current numbers. Two consequences hold regardless:

- **A cache entry pays off from the second use.** The first request costs a bit more; every hit after that costs much less.
- **`input_tokens` is not the prompt size.** With caching on, the full prompt is `input_tokens + cache_creation_input_tokens + cache_read_input_tokens`. An agent that "only uses 30 input tokens per call" may be sending 50,000.

The cache fields can be `null` in the SDK's types, so add them with `?? 0`.

## How long entries live

By default an entry lives **5 minutes**, and every read resets the timer. With steady traffic, such as tickets arriving every few seconds or an agent calling the model in a loop, the cache stays warm indefinitely.

For traffic with longer gaps, there's a 1-hour option, `cache_control: { type: "ephemeral", ttl: "1h" }`. Writes cost more (2× normal input), so it only pays off when requests sharing the prefix arrive between 5 and 60 minutes apart.

## Conversations: automatic caching

In a multi-turn conversation or a tool loop, the prefix grows every turn. You'd want the breakpoint on the newest message each time. The simplest way is a top-level `cache_control`, which puts the breakpoint on the last cacheable block of the request and moves it forward as the conversation grows:

```ts
const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 4000,
  cache_control: { type: "ephemeral" },   // cache everything up to the last block
  system: "You are a support assistant for Larkspur Home.",
  tools,
  messages,
});
```

Each turn then reads everything the previous turn wrote and writes only what was added. In a healthy loop, `cache_read_input_tokens` grows turn after turn while `cache_creation_input_tokens` stays small.

```warn header="Automatic caching on a one-off prompt is a surcharge"
In the triage example, automatic caching would put the breakpoint *after the ticket*, which is different every time. Each request would pay the write premium on a prefix no later request matches, and you'd never get a read. When requests share a beginning but end differently, put an explicit breakpoint at the end of the shared part, as we did above.
```

## Silent invalidators

A broken cache doesn't cause errors. Requests succeed, answers are fine, and the bill is higher. These are the usual causes, all of them changes to the prefix:

| In the prefix | Why it breaks caching |
|---|---|
| `new Date().toISOString()` in the system prompt | Every request has a different first line |
| A request ID or `crypto.randomUUID()` early in the prompt | Same |
| `JSON.stringify` of an object built in varying key order | Same data, different bytes |
| The user's name or ID in the system prompt | One prefix per user; nothing is shared across users |
| A different tool list per user or per turn | Tools come first, so everything after them misses |
| Switching models mid-conversation | Cache entries belong to one model |

The fix is always the same: make the prefix deterministic, and move anything that varies to the end, usually into the newest user message.

There are also a few limits to know:

- A request can have at most **4** breakpoints.
- Prefixes below a minimum length aren't cached at all: 512 tokens on current models, more on some older ones. There's no error; you'll simply see `cache_creation_input_tokens: 0`.
- An entry becomes readable once the first response that wrote it **starts streaming**. If you send 50 requests with the same prefix at the same moment, they all miss. Send one, wait for its first output, then send the rest.

## Prove it's working

Because a broken cache is silent, check it in code, not by eye. A test that sends the same prefix twice and asserts a cache read catches a regression the day it's introduced:

```ts
await triage("My order A-10234 arrived with a cracked leg.");
const second = await triage("I was charged twice for order A-10871.");
if (!second.usage.cache_read_input_tokens) {
  throw new Error("Expected a cache hit on the second request: something in the prefix changed");
}
```

In production, log the three usage fields for every request (see [Cost and latency tracking](info:cost-latency-tracking)) and watch the share of input served from cache. A sudden drop after a deploy points to a new invalidator.

To find one, save the full JSON bodies of two consecutive requests and diff them. The first difference before your breakpoint is the culprit.

```smart header="Other providers"
OpenAI caches long prompt prefixes automatically, without markers, and reports cached tokens in its usage data. Gemini offers both automatic caching and explicit cache objects you create and reference. The rule that matters carries over everywhere: only an identical prefix is reused, so stable content goes first.
```

## Summary

- Prompt caching reuses the processed beginning of a request. Reads cost a fraction of normal input and are faster; writes cost a bit more.
- It's a prefix match over `tools -> system -> messages`: one changed byte before the breakpoint means a miss.
- Mark the end of the shared part with `cache_control`; use top-level `cache_control` for growing conversations.
- Read `cache_creation_input_tokens` and `cache_read_input_tokens`; the full prompt is the sum of all three input fields.
- Keep timestamps, IDs, per-user data and changing tool lists out of the prefix.
- A broken cache is silent. Assert cache hits in a test and monitor them in production.
