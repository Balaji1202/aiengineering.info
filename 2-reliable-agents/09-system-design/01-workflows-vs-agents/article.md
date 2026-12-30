# Workflows vs agents

"Let's build an agent" is often the first idea and not always the best one. An agent is the most flexible way to use a model, and also the most expensive, the slowest, and the hardest to test. This article gives you a way to decide, before writing code, how much freedom a task should give the model.

## Three levels of freedom

There's a spectrum, and every LLM feature sits somewhere on it:

1. **A single call.** One request, one response. "Summarize this ticket." "Classify this email." Your code decides everything else.
2. **A workflow.** Several model calls and tools, connected by code you wrote. The steps and their order are fixed in advance; the model fills in each step. The triage pipeline from [Project 1](info:triage-plan) is a workflow: classify, extract the order ID, look it up, retrieve policy, draft a reply.
3. **An agent.** The model decides which tools to call, in what order, and when it's done, inside a loop your code runs ([The agent loop](info:agent-loop)). You control the tools and the limits; the model controls the path.

Moving down the list buys flexibility and costs predictability. A single call has one place to go wrong. A workflow has a few, each testable on its own. An agent can take a different path every time, and you test it by its outcomes.

| | Single call | Workflow | Agent |
|---|---|---|---|
| Who decides the steps | your code | your code | the model |
| Model calls per task | 1 | fixed, a few | varies, often 5 to 20 |
| Cost and latency | lowest, predictable | low, predictable | higher, varies by task |
| Testing | input → output | each step, then end to end | outcomes over many runs |
| Handles the unexpected | no | only what you planned | yes, within its tools |

The rule of thumb: **use the simplest level that does the job**, and move down only when you can name what the simpler one can't handle.

## Four questions before you build an agent

Anthropic's guidance on building agents suggests four questions. Answer them honestly before choosing an agent.

**1. Is the task complex enough?** If you can draw the decision tree, write it as code. An agent earns its place when the path depends on what it finds along the way and the branches are too many or too fuzzy to enumerate: a customer email that mixes two orders and a question, a bug that needs investigation, a research question with no known source.

**2. Is the task valuable enough?** An agent uses many more tokens than a single call: each turn resends the conversation, and the model thinks at every step ([Cost](info:cost)). That's fine for a task worth minutes of a person's time and wasteful for one worth a fraction of a cent. Estimate cost per task early, with real numbers from a prototype.

**3. Are all parts of the task doable?** Check that the model can do every step: each action has a tool, each tool has the access it needs, the information is available, and "done" is something you can check. An agent with one missing capability will flail on every task that needs it.

**4. What is the cost of an error, and how quickly will you notice?** Some mistakes are cheap and caught at once (a wrong draft that a person reviews). Others are expensive and silent (a refund to the wrong account, a message to the wrong customer). High-cost, hard-to-notice errors call for less autonomy: read-only tools, human approval, or a workflow where those steps are code ([Approvals](info:approvals)).

## Applying them at Larkspur

| Task | Complex? | Valuable? | Doable? | Cost of error | Design |
|---|---|---|---|---|---|
| Summarize a ticket for the queue view | no | low per ticket | yes | low, visible | single call |
| Triage: category, urgency, order, draft reply | moderate, but the steps are fixed | medium | yes | low: a person reviews the draft | workflow (Project 1) |
| Returns: label, refund, email | sometimes: messy emails | high: 10–15 minutes of a person's time | yes, with five tools | high: money and customer trust | agent with code-enforced limits (Project 2) |
| Weekly report: "why did returns go up?" | high: open-ended investigation | high | only if it can query sales and returns data | low: a person reads it | agent with read-only tools |

The returns case is the interesting one, because the answer is "yes, but". The happy path is a workflow. An agent helps with the messy minority of emails. And the cost of error is high, so the rules involving money and data stay in code where the model can't touch them ([Plan the returns agent](info:agent-plan)).

## The workflow version

For comparison, here is returns as a workflow. One model call turns the email into fields; code makes every decision.

```ts
import Anthropic from "@anthropic-ai/sdk";
import { zodOutputFormat } from "@anthropic-ai/sdk/helpers/zod";
import { z } from "zod";

const client = new Anthropic();

// Step 1 (model): turn the email into fields.
const ReturnRequest = z.object({
  order_id: z.string().nullable(),
  skus_or_item_names: z.array(z.string()),
  reason: z.enum(["damaged", "defective", "changed_mind", "unclear"]),
  wants: z.enum(["refund", "replacement", "unclear"]),
});
type ReturnRequest = z.infer<typeof ReturnRequest>;

async function extract(email: string): Promise<ReturnRequest> {
  const response = await client.messages.parse({
    model: "claude-opus-5-6",
    max_tokens: 4000,
    messages: [{ role: "user", content: `Extract the return request from this email. Use null or "unclear" when the email doesn't say.\n\n<email>\n${email}\n</email>` }],
    output_config: { format: zodOutputFormat(ReturnRequest) },
  });
  if (response.stop_reason !== "end_turn" || !response.parsed_output) {
    throw new Error(`extraction failed: ${response.stop_reason}`);
  }
  return response.parsed_output;
}

// Steps 2-5 (code): every decision is an if statement you can test.
type Outcome = { action: "ask_customer" | "escalate" | "label_and_refund" | "label_and_replace"; note: string };

export async function handleReturn(email: string): Promise<Outcome> {
  const req = await extract(email);
  if (!req.order_id) return { action: "ask_customer", note: "Which order is this about?" };
  if (req.reason === "unclear" || req.wants === "unclear") return { action: "escalate", note: "Unclear request" };
  // ...look up the order, check ownership, window and final sale, as in the returns agent...
  return req.wants === "refund"
    ? { action: "label_and_refund", note: `Refund ${req.skus_or_item_names.join(", ")}` }
    : { action: "label_and_replace", note: `Replace ${req.skus_or_item_names.join(", ")}` };
}
```

This version makes one model call per email instead of five or more, takes a second or two instead of many, and every branch can be unit-tested without a model ([Testing LLM code](info:testing-llm-code)). Prompt injection has much less to work with: the model's only output is four fields checked against a schema ([Structured outputs](info:schemas)).

What it can't do is anything you didn't plan. Two orders in one email, "refund the lamp but replace the rug", a question about shipping times alongside the return: each one lands in `escalate`, or worse, is squeezed into fields that don't fit. If those are 3% of your emails, escalating them to a person is a fine answer. If they're 30%, an agent starts to pay for itself.

```smart header="Start with the workflow"
Build the workflow first, even if you expect to need an agent. It gives you a baseline for cost, latency and quality, an eval set, and code (order lookup, policy checks, refunds) that the agent's tools will reuse. Then switch to an agent only if the eval shows the workflow failing on cases that matter.
```

## Mixing the two

The levels combine:

- **A workflow with an agentic step.** Most of the pipeline is fixed, and one step, such as "investigate why this delivery failed", is a small agent with read-only tools and a turn limit.
- **An agent with workflow guardrails.** The model chooses the path, but every tool enforces fixed rules in code: amounts computed, recipients fixed, approvals required. That's the design of the returns agent.
- **An agent that calls workflows as tools.** A `process_simple_return` tool runs the deterministic workflow; the agent handles everything else. The common case stays fast and predictable.

[Workflow patterns](info:workflow-patterns) catalogs the standard workflow shapes, and [Multi-agent systems](info:multi-agent) covers what happens when one agent isn't enough.

```warn header="An agent is not a quality badge"
Teams sometimes build an agent because it sounds more advanced, then spend months making it behave like the workflow they could have written in a week. Choose the design by the four questions, and be ready to move in either direction when your evals and cost reports say so.
```

## Summary

- There are three levels: a single call, a workflow (code decides the steps), and an agent (the model decides the steps). Use the simplest one that does the job.
- Before building an agent, ask: is the task complex enough, valuable enough, fully doable with the tools, and what does an error cost and how fast is it noticed?
- High-cost, hard-to-notice errors call for less autonomy: code-enforced rules, read-only tools, or human approval.
- Build the workflow first. It's a baseline, an eval set, and reusable code, and often it's all you need.
- The levels combine: workflows with an agentic step, agents with code guardrails, and agents that call workflows as tools.
