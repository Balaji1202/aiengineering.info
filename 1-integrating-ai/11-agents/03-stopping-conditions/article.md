# Stopping conditions

A loop needs an exit. In a normal program you write the condition; in an agent, the model mostly decides when it's done. Mostly. Models sometimes keep calling the same tool with the same arguments, wander through tool calls that don't help, or stop before the job is finished. And each turn costs money and time ([Count the cost of a run](info:agent-loop)).

So a production agent has two kinds of stopping conditions:

1. **The model's own signal**, `stop_reason`, handled correctly for every value.
2. **Limits enforced by your code**: turns, tokens, time, and progress, so the agent stops even when the model doesn't.

And one more question that's easy to forget: when the model says it's done, **is it?**

## The model's signal: every stop reason

The loop in [The agent loop](info:agent-loop) handled `end_turn` and `tool_use` and threw on anything else. Here's what each value means for an agent:

| `stop_reason` | Meaning | What the agent should do |
|---|---|---|
| `end_turn` | The model finished its turn. | Check the result, then stop. |
| `tool_use` | It wants tools run. | Run them, send the results, continue. |
| `max_tokens` | The response hit `max_tokens`. | Stop or retry with a higher limit. A cut-off `tool_use` block may have incomplete input: **never run it.** |
| `refusal` | The model declined. | Stop; don't run any tool calls in that response. Hand off to a human. |
| `pause_turn` | A server-side tool (such as web search) paused a long turn. | Send the conversation back as is; the model continues. |
| `stop_sequence` | It produced one of your `stop_sequences`. | Only if you set them; handle as your design requires. |
| `schema_enforcement_failed` | Output didn't match your structured-output schema. | Discard and retry ([Output repair](info:output-repair)). |

The general rule: **run tools only when `stop_reason` is `tool_use`.** Any other reason can leave half-written tool calls in the response.

## Limits your code enforces

Four limits cover most failures:

- **Max turns.** A hard cap on loop iterations. You've had this since the first version.
- **Token budget.** Turns differ in size; a turn that reads a 20,000-token document costs more than ten small ones. Summing `usage` across turns caps what one task can spend.
- **Time limit.** A customer waiting in a chat won't wait five minutes. A deadline for the whole task, and a per-request timeout so one slow call can't overrun it.
- **No progress.** The same tool called with the same arguments again and again is the classic stuck agent. A real result won't change on the fourth try.

When a limit is hit, the agent shouldn't throw. Return a result that says what happened, so the caller can decide: show the answer, retry, or [hand off to a human](info:escalation) with the conversation so far.

`guarded-agent.ts`:

```ts
import Anthropic from "@anthropic-ai/sdk";
import { tools, runTool } from "./tools.ts";

export type Limits = { maxTurns: number; maxTokens: number; maxMs: number; maxRepeats: number };

export type AgentResult =
  | { status: "done"; answer: string; turns: number; tokens: number }
  | { status: "stopped"; reason: string; turns: number; tokens: number };

const defaults: Limits = { maxTurns: 15, maxTokens: 200_000, maxMs: 120_000, maxRepeats: 3 };

export async function runAgent(client: Anthropic, task: string, limits: Limits = defaults): Promise<AgentResult> {
  const messages: Anthropic.MessageParam[] = [{ role: "user", content: task }];
  const deadline = Date.now() + limits.maxMs;
  const seenCalls = new Map<string, number>();
  let tokens = 0;

  for (let turn = 1; ; turn++) {
    if (turn > limits.maxTurns) return { status: "stopped", reason: "max turns", turns: turn - 1, tokens };
    if (tokens > limits.maxTokens) return { status: "stopped", reason: "token budget", turns: turn - 1, tokens };
    const msLeft = deadline - Date.now();
    if (msLeft <= 0) return { status: "stopped", reason: "time limit", turns: turn - 1, tokens };

    const response = await client.messages.create(
      {
        model: "claude-opus-5-6",
        max_tokens: 4000,
        system: "You are a Larkspur Home support agent. Use the tools to check facts before you answer.",
        tools,
        messages,
      },
      { timeout: msLeft },   // never wait past the deadline
    );
    tokens += response.usage.input_tokens + response.usage.output_tokens;
    messages.push({ role: "assistant", content: response.content });

    switch (response.stop_reason) {
      case "end_turn": {
        const answer = response.content
          .filter((block) => block.type === "text")
          .map((block) => block.text)
          .join("");
        return { status: "done", answer, turns: turn, tokens };
      }
      case "tool_use":
        break;   // handled below
      case "pause_turn":
        continue;   // a server tool paused; send the conversation back to let it continue
      default:
        // max_tokens, refusal, or anything new: don't run half-written tool calls
        return { status: "stopped", reason: `stop_reason ${response.stop_reason}`, turns: turn, tokens };
    }

    const results: Anthropic.ToolResultBlockParam[] = [];
    for (const block of response.content) {
      if (block.type !== "tool_use") continue;

      const key = `${block.name} ${JSON.stringify(block.input)}`;
      const repeats = (seenCalls.get(key) ?? 0) + 1;
      seenCalls.set(key, repeats);
      if (repeats > limits.maxRepeats) {
        return { status: "stopped", reason: `no progress: ${key} called ${repeats} times`, turns: turn, tokens };
      }

      try {
        const output = runTool(block.name, block.input as Record<string, string>);
        results.push({ type: "tool_result", tool_use_id: block.id, content: output });
      } catch (err) {
        results.push({ type: "tool_result", tool_use_id: block.id, content: String(err), is_error: true });
      }
    }
    messages.push({ role: "user", content: results });
  }
}
```

Some details worth a second look:

- **The token count includes input.** Every turn resends the whole conversation, so input tokens grow each turn; they're most of what a long run costs. The budget counts what you're billed for.
- **The request timeout is the time left**, in milliseconds. The SDK's default timeout is 10 minutes, far longer than a chat customer will wait. If the request times out, the SDK throws; the caller treats that like any [API error](info:api-errors).
- **Checks happen before each call,** so a run never starts a turn it can't afford. A single turn can still go over the token budget; the budget limits the damage, it doesn't predict it.
- **The repeat key is the tool name plus its exact input.** Calling `get_order` for two different orders is progress; calling it for the same order four times is not. Some legitimate patterns repeat calls (polling a status), so `maxRepeats` is configurable.

## Testing the limits

You don't want to wait for a real model to get stuck to find out whether your limits work. Because `runAgent` takes the client as a parameter, a test can pass a client whose "model" replays scripted responses. The SDK accepts a custom `fetch` function, so the fake needs no extra libraries. `fake-claude.ts`:

```ts
// Test helper: an Anthropic client whose "model" replays scripted responses.
import Anthropic from "@anthropic-ai/sdk";

type Step = { stop_reason: Anthropic.StopReason; content: unknown[]; usage?: { input_tokens: number; output_tokens: number } };

export function fakeClaude(script: Step[] | ((request: any, call: number) => Step)): Anthropic {
  let call = 0;
  return new Anthropic({
    apiKey: "test",
    maxRetries: 0,
    fetch: async (_url, init) => {
      const request = JSON.parse(String(init?.body));
      const step = typeof script === "function" ? script(request, call) : script[call];
      call++;
      if (!step) throw new Error(`fake model ran out of scripted steps at call ${call}`);
      const body = {
        id: `msg_fake_${call}`, type: "message", role: "assistant", model: request.model,
        stop_sequence: null, usage: { input_tokens: 100, output_tokens: 50 }, ...step,
      };
      return new Response(JSON.stringify(body), { status: 200, headers: { "content-type": "application/json" } });
    },
  });
}
```

Now script the failures:

```ts
import { runAgent } from "./guarded-agent.ts";
import { fakeClaude } from "./fake-claude.ts";

// A model that keeps asking for the same order
const stuck = fakeClaude(() => ({
  stop_reason: "tool_use",
  content: [{ type: "tool_use", id: `t${Math.random()}`, name: "get_order", input: { orderId: "A-1234" } }],
}));
console.log(await runAgent(stuck, "Where is order A-1234?"));

// A model that calls a different tool each turn, forever
const wanderer = fakeClaude((_request, call) => ({
  stop_reason: "tool_use",
  content: [{ type: "tool_use", id: `t${call}`, name: "search_policy", input: { query: `word${call}` } }],
}));
console.log(await runAgent(wanderer, "Tell me everything about your policies"));

// A response cut off by max_tokens
const cutOff = fakeClaude([{ stop_reason: "max_tokens", content: [{ type: "text", text: "Your order is" }] }]);
console.log(await runAgent(cutOff, "Where is order A-10871?"));
```

```
{
  status: 'stopped',
  reason: 'no progress: get_order {"orderId":"A-1234"} called 4 times',
  turns: 4,
  tokens: 600
}
{ status: 'stopped', reason: 'max turns', turns: 15, tokens: 2250 }
{
  status: 'stopped',
  reason: 'stop_reason max_tokens',
  turns: 1,
  tokens: 150
}
```

These are deterministic tests of *your* code. They run in milliseconds, cost nothing, and belong in CI. [Testing LLM code](info:testing-llm-code) builds on the idea.

## Is it really done?

`end_turn` means the model *thinks* it's done. Whether the task is done is a separate question, and for anything that matters, your code should check:

- **Required steps happened.** A refund question answered without calling `get_order` was answered from guesswork. You can detect that from the conversation.
- **The output has the right shape.** If the agent's final answer feeds another system, ask for it as [structured output](info:schemas), or give the agent a `finish` tool whose input schema is the result you need, and treat a call to `finish` as the only way to complete.
- **The result is consistent with the facts.** A reply that promises a refund must match a refund the tools actually issued.

When a check fails, you have the same options as with plans: send the model a specific message about what's missing and let it continue (once or twice), or stop with a status that sends the task to a human.

```smart header="Task budgets"
The Claude API has a beta feature called **task budgets**: you tell the model how many tokens it has for the whole agentic task, and it sees a running countdown and paces itself, wrapping up as the budget runs low. It's advisory, a target the model knows about, not a hard cap, so it complements your harness limits instead of replacing them. Check the [API docs](https://platform.claude.com/docs) for the current beta header, minimum budget, and supported models.
```

## Choosing the numbers

Don't guess limits; measure. Run your agent over an [eval set](info:first-eval) and record turns, tokens and time for the runs that succeed. Set each limit comfortably above what successful runs need (for example, above the 95th percentile), so the limits catch runaways without cutting off real work. Then log every stop reason in production ([Logging](info:logging)): a rise in "no progress" stops after a prompt change is a regression you want to see.

## Summary

- Handle every `stop_reason`: run tools only on `tool_use`, continue on `pause_turn`, and stop without running tools on `max_tokens`, `refusal` and anything unexpected.
- Enforce limits in code: max turns, a token budget that counts input and output, a deadline with per-request timeouts, and repeated-call detection.
- Return a result with a status and reason instead of throwing, so the caller can retry or hand off to a human.
- Test the limits with a scripted fake client; it's fast, free and deterministic.
- `end_turn` isn't proof of completion: check required steps, output shape, and consistency with what the tools did.
- Task budgets let the model pace itself; your harness limits still provide the hard stop.
- Set limits from measured successful runs, and log why every run stopped.
