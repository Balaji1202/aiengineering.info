# The context window

The **context window** is the amount of text, counted in [tokens](info:tokens), that a model can work with in a single request: everything it reads plus everything it writes. It's the model's entire world for that request. Whatever isn't in the window doesn't exist for the model.

This one idea explains a lot of LLM behavior that looks strange at first: why a chatbot "forgets", why agents get slower and more expensive the longer they run, and why "just give it all the documents" is usually the wrong design.

## Input plus output

A request has two parts that share the window:

```
┌──────────────────────── context window ────────────────────────┐
│  input: system prompt, tools, messages, documents  │  output   │
└─────────────────────────────────────────────────────┴──────────┘
```

The input is everything you send. The output is what the model writes, capped by your `max_tokens`. Both must fit.

The current Claude models used in this course (`claude-opus-5-6`, `claude-sonnet-5-6` and `claude-haiku-5-5`) have a 1M-token context window and can write up to 128K tokens in one response. A million tokens is several long books' worth of text, which is a lot, but not infinite, and as you'll see below, using it isn't free. Limits differ between models and change over time; [Limits and choosing a model](info:model-limits) shows how to look them up from the API instead of hard-coding them.

A request that doesn't fit is rejected with an error: the model doesn't silently drop the beginning for you.

```warn header="Large outputs need streaming"
A response of tens of thousands of tokens takes minutes to generate. Waiting for it in one HTTP request risks timeouts on the way. For large `max_tokens` values, use [streaming](info:streaming).
```

## The API is stateless

Here's the surprise for most developers. Run two requests in a row:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1000,
  messages: [{ role: "user", content: "My order number is A-10234." }],
});

const second = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1000,
  messages: [{ role: "user", content: "What's my order number?" }],
});

for (const block of second.content) {
  if (block.type === "text") {
    console.log(block.text);
  }
}
```

A typical result:

```
I don't have access to your order information. Could you share your order number, or tell me where I might find it?
```

The model doesn't remember the first request. There is no session on the server. Each call to `messages.create` is independent, like a REST call to a stateless service. The model is a function: context in, text out.

So how do chat apps remember? **Your code** keeps the conversation and sends all of it every time:

```ts
const messages: Anthropic.MessageParam[] = [
  { role: "user", content: "My order number is A-10234." },
  { role: "assistant", content: "Thanks! How can I help with order A-10234?" },
  { role: "user", content: "What's my order number?" },
];

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1000,
  messages,
});
```

A typical result:

```
Your order number is A-10234.
```

The model "remembers" because the earlier turns are in the window. [Messages and roles](info:messages) covers how to build a conversation like this properly.

```smart
The fact that the API is stateless is good news for engineers. Requests are independent, so you can retry them, route them to different models, replay them in tests, and scale horizontally, just like stateless HTTP services. The cost is that *you* own the state: what goes into the window on each call is your decision. Part 2 builds on this in [Conversation state vs task state](info:conversation-vs-task-state).
```

## Everything the model knows is in the window

For a single request, the model knows two kinds of things:

1. What it learned during training: language, general knowledge, coding patterns. This is fixed, and stops at a date ([Limits and choosing a model](info:model-limits)).
2. What's in the context window: your instructions, the customer's email, the order record you looked up, the policy you pasted in, the results of tool calls.

Nothing else. It doesn't know Larkspur's return policy unless you put it in the window. It doesn't know today's date unless you tell it. It doesn't know what the customer said in last week's ticket unless you include it.

This is the mental model behind most of Part 1. Prompting is about writing the instructions in the window well. [Tool calling](info:tools) lets the model ask your code to add information to the window. [RAG](info:rag) picks relevant documents and adds them to the window. [Context engineering](info:what-the-model-sees) is the discipline of deciding what goes in, in what order, and what stays out.

## Long context is not free

If the window holds a million tokens, why not put everything in it? Three reasons.

### Cost grows with every turn

You pay for input tokens on every request. In a conversation, each request re-sends the whole history, so the cost of a conversation grows faster than its length. Let's simulate a support chat: a 1,000-token system prompt, 300-token customer messages and 200-token replies.

```ts
const SYSTEM = 1000;      // tokens in the system prompt
const USER_TURN = 300;    // tokens per customer message
const REPLY = 200;        // tokens per model reply

let history = 0;
let totalInput = 0;

for (let turn = 1; turn <= 20; turn++) {
  const input = SYSTEM + history + USER_TURN;
  totalInput += input;
  history += USER_TURN + REPLY;
  if (turn === 1 || turn % 5 === 0) {
    console.log(`turn ${String(turn).padStart(2)}: input ${input} tokens, total so far ${totalInput}`);
  }
}
```

```
turn  1: input 1300 tokens, total so far 1300
turn  5: input 3300 tokens, total so far 11500
turn 10: input 5800 tokens, total so far 35500
turn 15: input 8300 tokens, total so far 72000
turn 20: input 10800 tokens, total so far 121000
```

Twenty turns of a modest chat add up to 121,000 input tokens, ten times what's in the final window. Agents are worse, because tool results (an order record, a search result) pile up in the history too. [Prompt caching](info:prompt-caching) makes the repeated prefix much cheaper, and [Keeping context small](info:small-context) shows how to stop the growth.

### Latency grows too

The model has to read every input token before it writes the first output token. A few thousand tokens is fast; hundreds of thousands take noticeably longer.

### Quality can suffer

A bigger window lets the model *see* more, but it doesn't guarantee the model *uses* all of it well. With a lot of loosely relevant material, an important detail can get less attention, or an outdated instruction buried in the middle can win over a newer one. How much this happens depends on the model and the task, so measure it on yours instead of assuming. The practical rule: give the model what it needs for this request, not everything you have.

```smart header="Other providers"
Every LLM API works the same way here: stateless requests, a context window shared by input and output, and per-token billing on everything you resend. Window sizes differ between providers and models. Some providers offer server-side conversation storage, which saves you from sending the history yourself; the model still reads it, and you still pay for it as input tokens.
```

## Summary

- The context window is the total number of tokens a model can handle in one request: input and output together.
- The API is stateless. The model remembers nothing between requests; your code keeps the history and sends it each time.
- For a given request, the model knows only its training and what's in the window. Instructions, data and documents must be put there.
- A large window isn't free: input cost and latency grow with every token, conversations grow faster than linearly, and quality can drop when relevant facts are buried in noise.
- Put in what the request needs; leave out the rest.
