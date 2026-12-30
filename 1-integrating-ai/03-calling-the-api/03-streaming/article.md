# Streaming

A model writes its answer one token at a time. With `messages.create`, your code waits until the last token is written and then gets everything at once. For a 400-word reply that can take many seconds, and the user stares at a spinner the whole time.

**Streaming** sends the answer as it's being written. The total time is the same, but the first words show up much sooner, and that's what users notice.

## Why stream

There are three reasons to stream:

1. **Perceived speed.** In a chat UI, text that starts appearing quickly feels fast, even when the full answer takes as long as before.
2. **Long outputs.** A non-streaming request holds one HTTP connection open until the whole answer is done. For large outputs that can run into HTTP timeouts. As a rule, stream anything that might produce more than a few thousand tokens. All current models can write up to 128K tokens in one response, and for outputs that large streaming is the only practical option.
3. **Early reaction.** You can show progress, cancel a request the user no longer wants, or start processing the first part of the output before the rest arrives.

When nobody is waiting, as in a nightly batch job, a short classification, or a structured result you'll parse as a whole, `messages.create` is simpler. Streaming doesn't make the model faster or cheaper.

## Your first stream

Replace `messages.create` with `messages.stream`:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const stream = client.messages.stream({
  model: "claude-opus-5-6",
  max_tokens: 2000,
  messages: [{
    role: "user",
    content: "Write a short, friendly reply to a customer whose oak side table (order A-10234) arrived with a cracked leg. Offer a replacement.",
  }],
});

stream.on("text", (delta) => {
  process.stdout.write(delta);
});

const message = await stream.finalMessage();
console.log();
console.log(`stop_reason: ${message.stop_reason}, output tokens: ${message.usage.output_tokens}`);
```

Run it and the reply types itself out in the terminal. A typical result, once finished:

```
Hi Maya, I'm so sorry your oak side table arrived with a cracked leg! ...
stop_reason: end_turn, output tokens: 96
```

Three things to notice:

- `messages.stream` takes exactly the same parameters as `messages.create`.
- There's no `await` in front of `messages.stream`. It returns a `MessageStream` object right away, and the request runs in the background.
- `stream.on("text", ...)` is called with each new piece of text, the **delta**. Use `process.stdout.write`, not `console.log`, so the pieces join up on one line.

`stream.finalMessage()` waits for the stream to finish and returns the complete message, the same `Message` object that `messages.create` would have returned, with `content`, `stop_reason` and `usage`. You get both the live text and the final result.

```smart header="Always call finalMessage()"
Even when you only care about the live text, `await stream.finalMessage()`. It's how you learn that the stream ended, how it ended (`stop_reason`), what it cost (`usage`), and whether it failed: if the stream breaks, the promise rejects with the error. Don't build your own `new Promise` around `.on("end")`; `finalMessage()` already handles completion, errors and aborts.
```

## Under the hood: server-sent events

Over HTTP, a stream is a response in **server-sent events** (SSE) format: a long-lived response where the server writes one small event at a time. The SDK parses them for you, but it's worth seeing them once. A `MessageStream` is also an async iterable, so you can loop over the raw events:

```ts
const stream = client.messages.stream({
  model: "claude-opus-5-6",
  max_tokens: 2000,
  messages: [{ role: "user", content: "In one sentence, what does a furniture store's returns team do?" }],
});

for await (const event of stream) {
  switch (event.type) {
    case "message_start":
      console.log(`[message_start] id=${event.message.id}`);
      break;
    case "content_block_start":
      console.log(`[content_block_start] index=${event.index} type=${event.content_block.type}`);
      break;
    case "content_block_delta":
      if (event.delta.type === "text_delta") {
        console.log(`[text_delta] ${JSON.stringify(event.delta.text)}`);
      }
      break;
    case "content_block_stop":
      console.log(`[content_block_stop] index=${event.index}`);
      break;
    case "message_delta":
      console.log(`[message_delta] stop_reason=${event.delta.stop_reason} output_tokens=${event.usage.output_tokens}`);
      break;
    case "message_stop":
      console.log("[message_stop]");
      break;
  }
}
```

A typical result:

```
[message_start] id=msg_01Hq7...
[content_block_start] index=0 type=thinking
[content_block_stop] index=0
[content_block_start] index=1 type=text
[text_delta] "A returns team"
[text_delta] " processes customer returns,"
[text_delta] " inspects returned items and arranges refunds or replacements."
[content_block_stop] index=1
[message_delta] stop_reason=end_turn output_tokens=58
[message_stop]
```

The events follow the shape of the final message:

| Event | When |
|---|---|
| `message_start` | Once, at the beginning. Carries the message ID and model. |
| `content_block_start` | A new content block begins (`thinking`, `text`, `tool_use`, ...). |
| `content_block_delta` | A piece of the current block, for example a `text_delta`. |
| `content_block_stop` | The block is complete. |
| `message_delta` | Near the end. Carries `stop_reason` and the final `usage`. |
| `message_stop` | Once, at the end. |

The first block here is `thinking`: current models think before they answer (see [Thinking and effort](info:thinking-and-effort)), and by default the thinking text itself isn't returned. That's one reason the first text can take a moment to appear. The `text` event we used earlier skips all this and gives you only the text deltas; drop down to raw events when you need more, such as showing tool calls as they happen.

## Streaming to a browser

In a web app, the model call happens on your server (the API key must never reach the browser), and the text has to travel on to the user. The simplest way is to pass the text deltas through as a plain streamed HTTP response.

The server, using Node's built-in `http` module:

```ts
import Anthropic from "@anthropic-ai/sdk";
import { createServer } from "node:http";

const client = new Anthropic();

const server = createServer(async (req, res) => {
  if (req.method !== "POST" || req.url !== "/api/reply") {
    res.writeHead(404).end();
    return;
  }

  let body = "";
  for await (const chunk of req) body += chunk;
  const { question } = JSON.parse(body) as { question: string };

  const stream = client.messages.stream({
    model: "claude-opus-5-6",
    max_tokens: 2000,
    system: "You are a support assistant for Larkspur Home. Keep answers short.",
    messages: [{ role: "user", content: question }],
  });

  // Stop generating (and paying) if the browser goes away.
  res.on("close", () => stream.abort());

  res.writeHead(200, { "content-type": "text/plain; charset=utf-8" });
  stream.on("text", (delta) => res.write(delta));

  try {
    await stream.finalMessage();
  } catch (err) {
    console.error(err);
  }
  res.end();
});

server.listen(3000, "127.0.0.1");
console.log("Listening on http://127.0.0.1:3000");
```

The browser reads the response body piece by piece with `fetch`:

```ts
const response = await fetch("/api/reply", {
  method: "POST",
  body: JSON.stringify({ question: "Can I return a lamp after 3 weeks?" }),
});

const reader = response.body!.getReader();
const decoder = new TextDecoder();
const output = document.querySelector("#answer")!;

while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  output.textContent += decoder.decode(value, { stream: true });
}
```

Sending only text keeps the browser code tiny and shows the user only the answer: no thinking blocks, no tool calls.

If the browser needs the full event stream, for example to show tool calls or the final `usage`, the SDK can relay it. On the server, return `new Response(stream.toReadableStream())`. In the browser, `MessageStream.fromReadableStream(response.body)` (imported from `@anthropic-ai/sdk/lib/MessageStream`) gives you back the same `.on("text")` and `finalMessage()` API, with no API key involved. This forwards every event, so filter on the server if users shouldn't see some of them.

```warn header="Proxies can buffer your stream"
Some reverse proxies, load balancers and serverless platforms collect the whole response before passing it on. Your stream works locally and arrives all at once in production. If that happens, check the buffering settings of every layer between the server and the browser. [Deploying](info:deploying) covers this.
```

## When a stream fails

A stream can fail halfway through: the network drops, or the API sends an error event in the middle. When it does, `finalMessage()` rejects, and the user has already seen part of the answer.

Two things differ from `messages.create`:

- The SDK retries a request that fails *before* the stream starts, just as it does for `create`. An error *during* the stream is not retried, because part of the output was already delivered. You decide what to do: show an error and a "try again" button, or retry the whole request and replace the partial text.
- An error event inside a stream arrives as a general `Anthropic.APIError`, even for overload. [Errors, rate limits and retries](info:api-errors) shows how to tell errors apart.

Also check `stop_reason` in the final message, exactly as with `create`. A stream that ends with `max_tokens` was cut off, even though it "finished" without an error.

```smart header="Other providers"
OpenAI, Gemini and most other providers stream over SSE too, and their SDKs offer a similar "iterate over events" interface. The event names and shapes differ, so streaming code is one of the less portable parts of an LLM app. Keep it in one module.
```

## Summary

- Streaming shows the answer as it's written. It improves perceived speed and avoids timeouts on long outputs; it doesn't make the model faster.
- `client.messages.stream(params)` takes the same parameters as `create`. Use `stream.on("text", ...)` for the text and `await stream.finalMessage()` for the complete message.
- Under the hood it's server-sent events: `message_start`, `content_block_start/delta/stop`, `message_delta` (with `stop_reason` and `usage`), `message_stop`.
- To reach a browser, stream from your server; never send the API key to the client. Abort the model stream when the client disconnects.
- Errors in the middle of a stream aren't retried. Handle the partial output, and still check `stop_reason`.
