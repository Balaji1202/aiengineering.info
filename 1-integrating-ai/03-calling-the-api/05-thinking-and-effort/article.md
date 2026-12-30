# Thinking and effort

Some questions need a moment's thought. "Is this a billing question?" doesn't. "The customer returned two of three chairs, one damaged, the order also had a table; how much do we refund, and does it need approval?" does.

Current Claude models can **think** before they answer: they write out intermediate reasoning, then give the final answer. In this article we see what that looks like in the API, how to control how much the model thinks with **effort**, and what it costs.

## Thinking is always on

On `claude-opus-5-6` and `claude-sonnet-5-6`, thinking is **adaptive** and always on. You don't switch it on; the model decides for each request how much to think, from nothing for an easy question to a lot for a hard one.

You've already met the evidence. In [Your first request](info:first-request) we warned that the response often starts with a `thinking` block before the `text` block, and in [Streaming](info:streaming) the first content block in the event log was `thinking`. That block is where the reasoning goes.

By default the **text** of that reasoning isn't returned. You get a `thinking` block with an empty `thinking` field, and the reasoning stays on the server. You still pay for it, as we'll see.

```warn header="You can't turn thinking off on current models"
Older tutorials send `thinking: { type: "enabled", budget_tokens: 4000 }` to switch thinking on with a fixed budget, or `thinking: { type: "disabled" }` to switch it off. Current Opus and Sonnet models reject both with a 400 error. Leave `thinking` out, and control the amount with `effort` instead.
```

## Effort

**Effort** tells the model how hard to work on a request. It's a field in `output_config`:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  output_config: { effort: "low" },
  messages: [{ role: "user", content: "Is 'Where is my package?' a shipping, returns, billing or other question? Answer with one word." }],
});
```

There are five levels:

| Effort | Use it for |
|---|---|
| `low` | Short, scoped tasks where speed matters more than depth: classification, extraction, routing. |
| `medium` | The default. A balance of quality, speed and cost. |
| `high` | Tasks where quality matters: tricky policy questions, careful writing, analysis. |
| `xhigh` | Long agentic and coding tasks that use many tools. |
| `max` | The hardest problems, when time and cost don't matter much. Gains can level off. |

Effort is broader than "how long to think". It affects how much work the model does overall: how much it reasons, how thorough its answer is, and, in an agent, how many tools it calls before it's satisfied. Lower effort means fewer tokens, which means a faster, cheaper response.

```warn header="Give high effort room to work"
Thinking counts toward `max_tokens`. At `xhigh` or `max`, the model can think for tens of thousands of tokens, and a small `max_tokens` cuts it off mid-thought with `stop_reason: "max_tokens"`. Set `max_tokens` generously (64000 is a reasonable start at those levels) and stream such requests, as [Streaming](info:streaming) explains.
```

## Seeing the reasoning

To get a readable summary of the reasoning, ask for it with `display: "summarized"`:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const order = {
  id: "A-10234",
  items: [{ sku: "TBL-OAK-S", name: "Oak side table", qty: 1, price: 189 }],
  status: "delivered",
  deliveredAt: "2026-11-24",
};

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  thinking: { type: "adaptive", display: "summarized" },
  output_config: { effort: "high" },
  system: `Larkspur return policy: returns within 30 days of delivery. Damaged items get a
free return label and a replacement or refund. Refunds over $100 need manager approval.`,
  messages: [{
    role: "user",
    content: `Today is 2026-12-20. Order: ${JSON.stringify(order)}
The customer says the table arrived cracked and wants a refund.
Is the return allowed, and does it need manager approval?`,
  }],
});

for (const block of response.content) {
  if (block.type === "thinking") {
    console.log(`[thinking] ${block.thinking}\n`);
  } else if (block.type === "text") {
    console.log(`[answer] ${block.text}`);
  }
}

console.log(`output tokens: ${response.usage.output_tokens}`);
console.log(`of which thinking: ${response.usage.output_tokens_details?.thinking_tokens}`);
```

A typical result:

```
[thinking] Delivered 2026-11-24, today 2026-12-20: 26 days, within the 30-day window.
The item is damaged, so it qualifies for a free return label and a refund. The refund
would be $189, which is over $100, so a manager must approve it.

[answer] Yes, the return is allowed: the table was delivered 26 days ago, within the
30-day window, and damaged items qualify for a free return label and a refund. The
$189 refund is over $100, so it needs manager approval.
output tokens: 412
of which thinking: 298
```

`{ type: "adaptive" }` is the same thinking mode the model uses anyway; `display: "summarized"` only changes what comes back.

A few things to know about the summary:

- It's a **summary**, not the full reasoning, and you pay for the full reasoning. In the example, most of the output tokens are thinking.
- It's useful for debugging ("why did it approve that?") and for internal tools. Be careful about showing it to customers: it can mention policy details or intermediate guesses you'd rather not show.
- When streaming, the summary arrives when its thinking block finishes, not word by word.
- It's not a guaranteed explanation of how the model reached the answer. Use it as a clue, and use [evals](info:first-eval) to judge quality.

## Thinking blocks in a conversation

When you continue a conversation, send the `thinking` blocks back exactly as you received them. That's what appending `response.content` does, as [Messages and roles](info:messages) recommended. Each thinking block carries a `signature` that ties it to the conversation, so don't edit, reorder or rewrite earlier blocks. A history with a changed thinking block can be rejected with a 400 error.

This matters most with tools, where the model's reasoning continues across several requests. [The tool loop](info:tool-loop) relies on it.

## Choosing an effort level

Higher effort usually means better answers on hard tasks, and always means more tokens and more time. The only way to know where your task sits is to measure. Run the same question at different levels:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const question = `A customer ordered 3 dining chairs at $149 each and a table at $899.
She returns 2 chairs, one of them damaged. Refunds over $100 need manager approval.
How much is refunded, and does it need approval?`;

const efforts = ["low", "medium", "high"] as const;

for (const effort of efforts) {
  const start = performance.now();
  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    output_config: { effort },
    messages: [{ role: "user", content: question }],
  });
  const ms = Math.round(performance.now() - start);

  const answer = response.content
    .filter((block) => block.type === "text")
    .map((block) => block.text)
    .join("");

  console.log(`--- effort: ${effort} (${ms} ms, ${response.usage.output_tokens} output tokens, ` +
    `${response.usage.output_tokens_details?.thinking_tokens ?? 0} thinking)`);
  console.log(answer);
}
```

On a question this size, all three levels will probably get it right, with different costs and times. That's the point: one example tells you little. To choose an effort level for a real feature, run a set of realistic examples at each level and compare quality, latency and cost. [A first eval](info:first-eval) shows how to build that set, and [Cost](info:cost) and [Latency](info:latency) come back to effort as a tuning knob.

Some starting points:

- **Classification, extraction, routing:** start at `low`. These tasks rarely benefit from deep reasoning, and they often run at high volume.
- **Customer-facing answers, policy questions:** the default `medium`, or `high` if evals show mistakes.
- **Agents with many tool calls:** `high` or `xhigh`. More effort up front can reduce the number of turns, so it doesn't always cost more in total.

```smart header="Thinking isn't a substitute for a good prompt"
A model that doesn't have the return policy won't reason its way to it. Thinking helps the model use what's in the context; it doesn't add facts. If answers are wrong, check the prompt and the context first ([Prompt basics](info:prompt-basics)), then try more effort.
```

```smart header="Other providers"
Most providers now offer reasoning models with a similar control. OpenAI calls it reasoning effort; Gemini uses a thinking budget or level. As with Claude, the raw reasoning is usually hidden or summarized and billed as output tokens. The names and levels differ, but the trade-off is the same.
```

## Summary

- Current Opus and Sonnet models always think adaptively. Don't send `budget_tokens` or `type: "disabled"`; they return 400.
- Control how hard the model works with `output_config: { effort }`: `low`, `medium` (default), `high`, `xhigh`, `max`.
- Thinking tokens are billed as output tokens; `usage.output_tokens_details.thinking_tokens` shows how many. Thinking also counts toward `max_tokens`.
- Thinking text is hidden by default. `thinking: { type: "adaptive", display: "summarized" }` returns a summary, useful for debugging.
- Send thinking blocks back unchanged in multi-turn conversations.
- Pick effort per task by measuring quality, latency and cost on real examples.
