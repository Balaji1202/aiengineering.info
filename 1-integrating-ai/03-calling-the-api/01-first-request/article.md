# Your first request

Everything you'll build in this tutorial, from a one-line classifier to a multi-step agent, comes down to the same thing: your code sends text to a model over HTTP, and the model sends text back. In this article we make that call, look at every part of the response, and see what each part is for.

We'll use **Larkspur Home**, the online store that appears throughout the tutorial. Its support team gets hundreds of emails a day, and our first job is small: ask a model to summarize one of them.

## Install the SDK

In the project you created in [Project setup](info:setup), install the official SDK:

```bash
npm install @anthropic-ai/sdk
```

The SDK reads your API key from the `ANTHROPIC_API_KEY` environment variable, so there's nothing to paste into the code.

## The request

Create `summarize.ts`:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();   // reads ANTHROPIC_API_KEY from the environment

const email = `Hi, I ordered the oak side table (order A-10234) two weeks ago.
It arrived today with a cracked leg. Can I get a replacement? I need it before
my parents visit on Saturday. - Maya`;

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1000,
  messages: [
    { role: "user", content: `Summarize this support email in one sentence:\n\n${email}` },
  ],
});

for (const block of response.content) {
  if (block.type === "text") {
    console.log(block.text);
  }
}
```

Run it:

```bash
node summarize.ts
```

A typical result:

```
A customer's oak side table (order A-10234) arrived with a cracked leg, and she wants a replacement before Saturday.
```

Your sentence will be worded differently. Models don't return the same text every time; [Sampling](info:sampling) explains why.

Three fields make up the request:

- `model` says which model to run. Models differ in quality, speed and price; [Limits and choosing a model](info:model-limits) covers how to pick one.
- `max_tokens` is the most the model may write, counted in [tokens](info:tokens). It's a safety limit, not a target: the model stops earlier when it's done.
- `messages` is the conversation so far. Here it's one message from the `user`. In [Messages and roles](info:messages) we'll add more.

## The response

Print the whole response to see what came back:

```ts
console.log(JSON.stringify(response, null, 2));
```

Trimmed to the important fields:

```json
{
  "id": "msg_01XbR4...",
  "model": "claude-opus-5-6",
  "role": "assistant",
  "content": [
    { "type": "text", "text": "A customer's oak side table (order A-10234) arrived..." }
  ],
  "stop_reason": "end_turn",
  "usage": { "input_tokens": 78, "output_tokens": 31 }
}
```

### content is a list of blocks

`content` is an array, not a string. A response can hold several **content blocks** of different types: plain `text`, a request to call a tool (`tool_use`, see [Tool calling](info:tools)), or a summary of the model's reasoning (`thinking`, see [Thinking and effort](info:thinking-and-effort)).

That's why the example loops over the blocks and checks `block.type` first. TypeScript enforces it: `response.content[0].text` doesn't compile, because the first block isn't guaranteed to be text.

```warn header="Don't assume content[0] is the answer"
On current models the response often starts with a `thinking` block, and the text comes after it. Code that reads `content[0]` breaks as soon as that happens. Always look for the block type you want.
```

### stop_reason says why it stopped

Always check `stop_reason` before you trust the output:

| `stop_reason` | Meaning | What to do |
|---|---|---|
| `end_turn` | The model finished. | Use the output. |
| `max_tokens` | It hit your `max_tokens` limit mid-answer. | The text is cut off. Raise the limit, or ask for less. |
| `tool_use` | It wants to call a tool. | Run the tool ([The tool loop](info:tool-loop)). |
| `refusal` | It declined the request. | Don't show partial output; see [Errors, rate limits and retries](info:api-errors). |

A truncated answer looks like a normal one if you don't check. A summary cut off at "and she wants a" will happily flow into your database.

### usage is what you pay for

`usage` counts the tokens the model read (`input_tokens`) and wrote (`output_tokens`). You're billed per token, at a different price for input and output, so these two numbers are the start of every cost calculation. Log them from day one; [Cost and latency tracking](info:cost-latency-tracking) builds on them.

## Under the hood: it's just HTTP

The SDK is a thin layer over one HTTP endpoint, `POST /v1/messages`. Here is the same request with `curl`:

```bash
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 1000,
    "messages": [{ "role": "user", "content": "Summarize this support email in one sentence: ..." }]
  }'
```

The `anthropic-version` header pins the API version, so the request keeps working the same way when the API changes; the SDK sends it for you.

Seeing the raw request helps when you debug: the JSON body is exactly the object you pass to `messages.create`. In real code, use the SDK. It adds types, sensible timeouts and automatic retries, which you'd otherwise write yourself.

```smart header="Other providers"
OpenAI, Google Gemini and others follow the same shape: a model name, a list of messages with roles, and a response with content and token usage. Field names differ. For example, OpenAI's Responses API returns `output` instead of `content`. Once you understand one API, the others take an afternoon.
```

## Summary

- A model call is an HTTP request: `client.messages.create({ model, max_tokens, messages })`.
- `response.content` is a list of typed blocks; find the block type you need instead of reading `content[0]`.
- Check `stop_reason` before you use the output; `max_tokens` means the answer was cut off.
- `usage` tells you how many tokens you paid for. Log it from the start.
- The SDK wraps one endpoint, `POST /v1/messages`, and adds types, timeouts and retries.
