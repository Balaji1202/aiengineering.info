# Keeping context small

Current models accept a million tokens of context. That makes it tempting to stop thinking about size: put the whole handbook in, keep every message forever, return full database rows from every tool. It works in a demo. In production, every one of those tokens is paid for on every request, slows down every response, and gives the model more to wade through (see [What the model sees](info:what-the-model-sees)). And conversations that grow without limit eventually hit the limit anyway.

This article is a toolbox for keeping context small, roughly in the order you should reach for the tools: don't add what isn't needed, shrink what you do add, and only then deal with long conversations.

## Don't put it in

The cheapest token is the one you never send. Before you trim anything, ask whether it needed to be in the context at all:

- **Fetch on demand instead of preloading.** Don't put the customer's whole order history in the prompt "in case". Give the model a `get_order` tool, and it fetches the one order the conversation is about.
- **Retrieve instead of stuffing.** Don't include the 40-page policy handbook in every request; search it and include the two relevant paragraphs. That's [RAG](info:rag). (When the document is small and reused often, including it with [prompt caching](info:prompt-caching) can be the better trade; [When RAG helps](info:when-rag) compares the two.)
- **Keep task state in your database.** The model doesn't need a transcript of everything that happened to know where a task stands. A short status object ("label created, refund pending approval") does the job. [Conversation vs task state](info:conversation-vs-task-state) develops this.

## Shrink tool results at the source

Tool results are usually the largest part of an agent's context, and they're entirely under your control. [Designing good tools](info:tool-design#return-what-the-model-needs-and-nothing-more) covered selecting fields. For tools that return long text, such as order notes, emails or documents, cut the text to a budget and **tell the model it was cut** and how to get more:

```ts
export function truncateForModel(text: string, maxChars: number, hint: string): string {
  if (text.length <= maxChars) return text;
  const omitted = text.length - maxChars;
  return `${text.slice(0, maxChars)}\n[... ${omitted} more characters omitted. ${hint}]`;
}

const notes = "Customer called about delivery. ".repeat(100);
console.log(truncateForModel(notes, 120, "Call get_order_notes with offset=120 to read more."));
```

```
Customer called about delivery. Customer called about delivery. Customer called about delivery. Customer called about de
[... 3080 more characters omitted. Call get_order_notes with offset=120 to read more.]
```

The note matters. Without it, the model believes it has seen everything and may confidently answer from a fragment. With it, the model knows there's more, and has a way to get it if it needs to.

Apply the same idea to lists: return the top 5 search results, not 50; the 10 most recent orders, with a total count. Decide the budget per tool, by asking how much the model needs for the task, not how much the database has.

## Long conversations

Even with small tool results, a long chat or a long-running agent grows turn by turn. At some point you need to send less than the full history. How you do that matters more than you might expect, for two reasons.

**Editing history breaks the cache.** Caching is a prefix match. If you delete or change an early message, everything after it is a cache miss, and you pay full price for the whole conversation again.

**Editing history invalidates the model's earlier thinking.** On current Claude models, each `thinking` block the model returns is tied to the exact conversation that came before it. If you send it back after editing an *earlier* message, the API can't use it: on Claude Opus 5.6 and Sonnet 5.6 such a request fails with a 400 error. Appending new messages is always fine. Rewriting old ones is not.

So the rule for a conversation in progress is: **append only**. When it gets too long, don't snip pieces out of the middle. Use one of the three approaches below.

### 1. Compact: start over from a summary

The recommended client-side approach is simple: ask the model to summarize the conversation so far, then **start a new conversation** whose first message is that summary. Nothing from the old conversation is replayed, so there's nothing to mismatch.

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const SUMMARY_PROMPT = `Summarize this support conversation so another agent can continue it.
Keep: the customer's name and order IDs, what they asked for, what was checked or promised,
and anything still open. Leave out greetings and small talk.`;

export async function compact(messages: Anthropic.MessageParam[]): Promise<Anthropic.MessageParam[]> {
  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 4000,
    messages: [...messages, { role: "user", content: SUMMARY_PROMPT }],
  });
  if (response.stop_reason !== "end_turn") throw new Error(`Summary failed: ${response.stop_reason}`);

  const summary = response.content
    .filter((block) => block.type === "text")
    .map((block) => block.text)
    .join("");

  // A fresh conversation that starts from the summary
  return [{ role: "user", content: `<conversation_so_far>\n${summary}\n</conversation_so_far>` }];
}
```

The summary request only appends to the existing history, so with caching on it reads the cached conversation instead of paying for it again. The conversation you continue with is short. The customer's next message is appended after the summary, and the loop carries on.

The weak point is the summary itself: whatever it leaves out is gone. That's why the prompt says exactly what to keep. Order IDs, promises made to the customer and open questions are the things that hurt most when lost. Compact between turns, never while a `tool_use` is waiting for its result.

### 2. A sliding window, with thinking removed

For a chat where old turns really don't matter, you can keep only the most recent messages. Two details make that safe: cut at a point where a new user turn starts, so no `tool_use` loses its `tool_result`, and remove the `thinking` blocks from the turns you keep, since they were produced with the older history present:

```ts
import type Anthropic from "@anthropic-ai/sdk";

// A user turn that starts something new: not a batch of tool results
function isNewUserTurn(message: Anthropic.MessageParam): boolean {
  if (message.role !== "user") return false;
  if (typeof message.content === "string") return true;
  return !message.content.some((block) => block.type === "tool_result");
}

export function keepRecent(messages: Anthropic.MessageParam[], maxMessages: number): Anthropic.MessageParam[] {
  // Start at the first new user turn inside the window, so no tool_use loses its tool_result
  let start = Math.max(0, messages.length - maxMessages);
  while (start < messages.length && !isNewUserTurn(messages[start])) start++;
  if (start === messages.length) return messages;   // no safe cut point: keep everything

  // Thinking blocks are tied to the history they were written in: drop them from kept turns
  return messages.slice(start).map((message) => {
    if (message.role !== "assistant" || typeof message.content === "string") return message;
    return {
      ...message,
      content: message.content.filter(
        (block) => block.type !== "thinking" && block.type !== "redacted_thinking",
      ),
    };
  });
}
```

On a seven-message chat about order A-10871, `keepRecent(history, 4)` starts at the next new user turn and strips the thinking from the assistant reply it keeps:

```
user      Thanks. Can I add a second lamp to it?
assistant text
user      OK, and what's your return window?
```

The window loses information silently: here, the model no longer knows which order "it" refers to. That's acceptable for casual chat and dangerous for a task in progress, where compaction is the better choice. Each time the window moves, the cache restarts too, so move it in large steps rather than one message at a time.

### 3. Let the API manage it

The API can also do this work server-side, as beta features:

- **Compaction** summarizes earlier context automatically when the conversation passes a size threshold, and returns a `compaction` block that you send back with the rest of the history.
- **Context editing** clears old tool results (and optionally thinking blocks) from the transcript as it grows, without summarizing.

Neither counts as you editing the history, so they're safe with thinking blocks. A sketch of compaction:

```ts
const messages: Anthropic.Beta.BetaMessageParam[] = [ /* the conversation so far */ ];

const response = await client.beta.messages.create({
  betas: ["compact-2026-01-12"],
  model: "claude-opus-5-6",
  max_tokens: 4000,
  messages,
  context_management: {
    edits: [{ type: "compact_20260112" }],
  },
});

// Append the full content: a compaction block must go back on the next request
messages.push({ role: "assistant", content: response.content });
```

Beta features change; check the compaction and context-editing pages in the docs for current names and options before you depend on them. [Context over many turns](info:long-running-context) shows how to use both in a long-running agent.

## Know when to act

All of this needs a measurement: how big is the context right now? The API tells you on every response. Remember from [Prompt caching](info:prompt-caching#reading-the-usage-fields) that `input_tokens` alone is only the uncached part:

```ts
export function promptTokens(usage: Anthropic.Usage): number {
  return usage.input_tokens + (usage.cache_creation_input_tokens ?? 0) + (usage.cache_read_input_tokens ?? 0);
}
```

Log it per turn and pick a budget well below the model's limit, based on cost and latency rather than the maximum the window allows. When a conversation passes the budget, compact it.

```warn header="Don't remove things the model was told"
Trimming is not a way to take back an instruction or a fact. If something sensitive got into a conversation, such as a customer's full card number pasted into a message, deleting just that message isn't enough. Remove it everywhere it appears, and drop the thinking blocks that come after it, since they may reflect it. [Data leakage](info:data-leakage) covers this case.
```

## Summary

- Keep context small for cost, latency and accuracy, not just to fit the window.
- First, don't add it: fetch with tools, retrieve instead of stuffing, keep task state in your database.
- Shrink tool results at the source, and tell the model when a result was truncated and how to get more.
- Treat a conversation in progress as append-only. Editing earlier turns breaks the cache, and on current models invalidates thinking blocks (a 400 on Opus 5.6 and Sonnet 5.6).
- When a conversation is too long, compact it into a summary and start fresh, or use a sliding window that cuts at a new user turn and drops thinking from kept turns, or let the API's compaction and context editing do it.
- Measure the full prompt size (`input_tokens` plus both cache fields) on every turn and act at a budget you choose.
