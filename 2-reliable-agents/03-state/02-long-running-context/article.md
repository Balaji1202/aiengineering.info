# Context over many turns

Ask Larkspur's returns agent to "go through yesterday's 30 damaged-item claims and propose a decision for each", and after an hour of tool calls it is resending a transcript of 150,000 tokens on every turn, most of it tracking histories it read twenty claims ago.

[Keeping context small](info:small-context) introduced the tools for this: sliding windows, summaries, and the API's compaction and context editing. This article is about using them in an agent that runs for many turns: how to see the problem coming, which tool to pick, and how to make sure that shrinking the transcript doesn't lose the work.

## Why the context grows

Every turn of a [tool loop](info:tool-loop) adds an assistant message with a tool call and a user message with its result, and the API is stateless, so all of it is sent again on the next call. In an agent, the tool results are almost always the biggest part:

| Per claim | Typical size |
|---|---|
| The model's reasoning and tool calls | 300–600 tokens |
| `get_claim` (the customer's description, photo notes) | 800 tokens |
| `get_tracking_events` (every carrier scan) | 2,500 tokens |
| `search_policy` (three policy sections) | 600 tokens |

About 4,000 tokens per claim, and none of it is ever removed. After 30 claims the history is 130,000 tokens, and the claim being worked on now is a small part of it.

## Measure it on every turn

You can't manage what you don't log. Every response tells you how big the prompt was; remember that `input_tokens` alone is only the uncached part ([Prompt caching](info:prompt-caching#reading-the-usage-fields)):

```ts
import Anthropic from "@anthropic-ai/sdk";

// The full prompt size: uncached input plus both cache fields.
export function promptTokens(usage: Anthropic.Usage): number {
  return usage.input_tokens + (usage.cache_creation_input_tokens ?? 0) + (usage.cache_read_input_tokens ?? 0);
}

export function logTurn(turn: number, usage: Anthropic.Usage): void {
  console.log(
    `turn ${String(turn).padStart(2)}  prompt ${promptTokens(usage).toLocaleString("en-US").padStart(8)}  ` +
    `output ${usage.output_tokens.toLocaleString("en-US").padStart(6)}`,
  );
}
```

Call `logTurn` after each response in the loop. A typical run of the claim review:

```
turn  1  prompt    5,912  output    412
turn  2  prompt    9,840  output    388
...
turn 15  prompt   64,770  output    421
```

That's about 4,400 tokens a turn: another 20 turns and each call sends more than 150,000 tokens.

To check a size *before* sending, for example when you resume a saved conversation, count it with `messages.countTokens`. It takes the same `model`, `system`, `tools` and `messages` as a real request, and it's free:

```ts
const count = await client.messages.countTokens({ model: MODEL, system: SYSTEM, tools: TOOLS, messages });
console.log(count.input_tokens);   // 41873
```

## What goes wrong, in order

A growing context causes four problems, and the hard limit comes last:

1. **Cost.** Every turn pays for the whole history again. Caching makes the repeated part cheap, not free ([Cost](info:cost)).
2. **Latency.** A longer prompt takes longer to process, even when cached.
3. **Quality.** With 30 tracking histories in context, the chance rises that the model mixes up two claims, or reuses a detail from claim 12 while deciding claim 27. This starts long before the window is full.
4. **The window.** Eventually the request no longer fits, and the API rejects it.

So don't pick your limit from the model's window size. Pick a **budget** from cost, latency and your eval results, well below the window, and act when a session passes it.

```smart header="The best fix is a shorter task"
Before reaching for the techniques below, ask whether this should be one session at all. Thirty claims are thirty independent tasks: run each in its own short conversation and keep the results in your database ([Conversation state vs task state](info:conversation-vs-task-state)). Each one then starts with a small context, and a failure on claim 17 doesn't affect claim 18. Long sessions are for work that really depends on what came before: a long investigation, a coding task, a conversation with a person.
```

## Context editing: clear old tool results

When the bulk of the context is tool results the model no longer needs, the simplest fix is to drop them. **Context editing** does this on the server: before the prompt reaches the model, the API removes the oldest tool results from what the model sees. It's a beta feature, so the request goes through `client.beta.messages` with the beta flag `context-management-2025-06-27`:

```ts
const response = await client.beta.messages.create({
  betas: ["context-management-2025-06-27"],
  model: "claude-opus-5-6",
  max_tokens: 16000,
  system: SYSTEM,
  tools: TOOLS,
  messages,
  context_management: {
    edits: [{
      type: "clear_tool_uses_20250919",
      trigger: { type: "input_tokens", value: 80_000 },        // start clearing past 80K tokens
      keep: { type: "tool_uses", value: 6 },                   // keep the 6 most recent tool calls
      clear_at_least: { type: "input_tokens", value: 20_000 }, // clear in big steps, or not at all
      exclude_tools: ["record_decision"],                      // never clear these
    }],
  },
});

for (const edit of response.context_management?.applied_edits ?? []) {
  console.log(edit.type, edit.cleared_input_tokens);
}

// Append the response as usual: your copy of the history stays complete
messages.push({ role: "assistant", content: response.content });
```

`messages` and `TOOLS` use the beta types here, `Anthropic.Beta.BetaMessageParam[]` and `Anthropic.Beta.BetaTool[]`. On a turn where clearing happened, a typical output is:

```
clear_tool_uses_20250919 41260
```

The options:

- **`trigger`**: when clearing starts, in input tokens or in number of tool uses. The default is 100,000 input tokens.
- **`keep`**: how many of the most recent tool calls and results survive. The default is 3. The claim in progress needs its own lookups, so keep enough for one claim.
- **`clear_at_least`**: the minimum to clear in one go. If the API can't clear that much, it clears nothing. This matters for caching, as we'll see.
- **`exclude_tools`**: tools whose results are never cleared. `record_decision` returns the confirmation for each decision; keeping those lets the model see what it has already done.

The edit happens on the server only. Your `messages` array keeps everything, so your logs and traces are complete, and you don't edit the history yourself, which on current models would invalidate thinking blocks ([Keeping context small](info:small-context)).

A second strategy, `clear_thinking_20251015`, clears old thinking blocks and keeps the most recent turns' (`keep: { type: "thinking_turns", value: 2 }`). If you use both, it must come first in the `edits` array.

```warn header="Cleared means gone"
After a result is cleared, the model can't see it. If it needs the tracking history of claim 12 again, it has to call the tool again, and a model that doesn't realize what's missing may guess instead. Clear only results that are cheap to fetch again, keep what records progress with `exclude_tools`, and check with your eval that answers late in a session are as good as early ones.
```

## Compaction: summarize and continue

Clearing works when old results are disposable. When the *history itself* matters, such as what the manager asked for, what was tried and what was decided, you want a summary instead. **Compaction** does this on the server: when the prompt passes a threshold, the model writes a summary of the conversation so far, and the API continues from the summary. It's a beta feature with the flag `compact-2026-01-12`:

```ts
const response = await client.beta.messages.create({
  betas: ["compact-2026-01-12"],
  model: "claude-opus-5-6",
  max_tokens: 16000,                 // also caps the summary: keep it at 16K or more
  // A breakpoint at the end of the system prompt: its cache survives compaction
  system: [{ type: "text", text: SYSTEM, cache_control: { type: "ephemeral" } }],
  tools: TOOLS,
  messages,
  context_management: {
    edits: [{
      type: "compact_20260112",
      trigger: { type: "input_tokens", value: 120_000 },
      instructions:
        "Summarize this claim review session. Keep: every claim ID already decided and its decision, " +
        "the claim being worked on now and what is known about it, and any instruction the manager gave. " +
        "Drop raw tool output. Never include customer payment details.",
    }],
  },
});

// Append the whole content: the compaction block must go back on the next request
messages.push({ role: "assistant", content: response.content });
```

When the trigger is reached, the response contains a `compaction` block holding the summary, followed by the model's normal answer. On later requests, the API ignores everything before the last compaction block, so the prompt shrinks back to the system prompt, the summary and the turns after it.

Three details decide whether this works in production:

- **Append `response.content`, not just the text.** Drop the compaction block and the next request sends the full history again, which is how you hit the window anyway.
- **`max_tokens` caps the summary too.** Set it too low and the summary is cut off or missing, with no error. Use at least 16,000 on Opus 5.6.
- **`instructions` replaces the default summarization prompt entirely.** Write it for your task: say what must survive. If your system prompt tells the model never to reveal certain values, repeat that rule here, because your prompt replaces the default one that respects it. The default trigger is 150,000 tokens and the minimum is 50,000.

The summary is for the model. It can contain anything the conversation contained, including details you'd never show a customer. Show users only the text blocks:

```ts
const visible = response.content
  .filter((block): block is Anthropic.Beta.BetaTextBlock => block.type === "text")
  .map((block) => block.text)
  .join("");
```

Compaction is an extra model call, and the top-level `usage` doesn't include it. When a compaction happened, `usage.iterations` lists it as a separate entry of type `"compaction"`; add up all the entries to get what you're billed:

```ts
const iterations = response.usage.iterations ?? [];
const compacted = iterations.some((it) => it.type === "compaction");
const billedOutput = compacted
  ? iterations.reduce((sum, it) => sum + it.output_tokens, 0)
  : response.usage.output_tokens;
```

```smart header="Compaction on demand"
The threshold form shown here runs inside an ordinary request when the prompt passes the trigger. The API also offers compaction on demand, where your code sends a separate compaction request when it decides to, and can keep the most recent turns word for word. The docs recommend it where it's available. It's a different beta with a different parameter, so read the compaction pages in the docs before choosing.
```

## Caching, edits and compaction

[Prompt caching](info:prompt-caching) works on prefixes: any change to the prompt invalidates the cache from that point on. Both techniques change the prompt, so each one costs a cache rebuild:

- **Clearing tool results** invalidates the cache from the first cleared result onward. That's why `clear_at_least` exists: clearing 40,000 tokens once, then running many turns on the smaller prompt, pays off; clearing 2,000 tokens every turn rebuilds the cache every turn and can cost more than it saves.
- **Compaction** replaces the whole history with a summary, so the history's cache starts over. A `cache_control` breakpoint at the end of the system prompt, as in the example above, keeps the system prompt's cache, so only the summary is written again.

Set triggers high enough that these events are rare. A session that compacts every few turns needs a higher budget or a split.

## Keep the work outside the transcript

A summary is written by a model, and it can leave things out. If the only record that claim C-3318 was approved is a `tool_result` in the middle of the transcript, a compaction can turn it into "several claims were approved", and a clearing pass can remove it entirely.

So the rule from [Conversation state vs task state](info:conversation-vs-task-state) matters even more here: **your code writes task state to your database when something happens.** For the claim review:

- `record_decision` writes the decision to the database before it returns. The transcript holds a copy; the database holds the fact.
- A `list_decisions` tool reads the decisions made so far in this session, so after a compaction the model can check what's done instead of trusting the summary.
- Progress shown to the manager ("17 of 30 decided") comes from the database, never from the summary.

With that in place, losing detail from the transcript costs some efficiency, not correctness. For facts that should outlive the session itself, see [Memory](info:memory).

## Choosing

| Situation | Use |
|---|---|
| Independent items (claims, tickets, orders) | Split into one short task per item |
| Context dominated by old tool results that can be fetched again | Context editing (`clear_tool_uses`) |
| The history matters: instructions, decisions, what was tried | Compaction |
| A chat where only recent turns matter | A sliding window ([Keeping context small](info:small-context)) |
| Facts needed in future sessions | Your database, or memory |

These aren't exclusive choices for a system: the same agent can split independent work into short tasks, use compaction for the long investigations that remain, and record every decision in the database throughout. Before putting context editing and compaction in the same request, check the docs for how they interact.

## Summary

- In a long-running agent, the context grows on every turn, mostly from tool results.
- Log the full prompt size (`input_tokens` plus both cache fields) per turn, and use `countTokens` before resuming a saved conversation.
- Cost, latency and accuracy degrade well before the window is full: set a budget below it.
- Prefer short tasks: independent items don't belong in one session.
- Context editing clears old tool results on the server; keep enough recent calls, protect progress records with `exclude_tools`, and clear in large steps.
- Compaction summarizes and continues: append the full `response.content`, give `max_tokens` at least 16,000, write `instructions` for your task, and never show the summary to users.
- Both reset part of the prompt cache, so trigger them rarely.
- Record task state in your database as it happens, so no summary or clearing can lose it.
