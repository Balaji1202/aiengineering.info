deep: true

---

# Multi-agent systems

This deep dive builds on [Workflows vs agents](info:workflows-vs-agents) and [Workflow patterns](info:workflow-patterns). You can skip it: the course's project is a single agent, and most production systems should be. Continue with [Plan the returns agent](info:agent-plan), and come back when one agent's context really can't hold the job.

A multi-agent system is several agents working on one task: usually a lead agent that delegates pieces of work to **subagents**, each running its own loop with its own context, and combines what they report. It's the most powerful design in this chapter and the easiest to overuse. This article covers what it buys, what it costs, and how to build the simple version.

## Why split an agent

One agent with all the tools works well until the task gets wide. Imagine asking Larkspur's analytics agent: "Why did returns of outdoor furniture double this quarter?" To answer, it might read return reasons for 30 products, check supplier changes, compare shipping damage reports by carrier, and look at reviews. In one loop, every tool result stays in the conversation. By the time it's checked the tenth product, the context is full of raw data about the first nine, each turn re-reads all of it ([Cost](info:cost)), and details from early results get lost in the noise ([What the model sees](info:what-the-model-sees)).

Splitting helps in three ways:

- **Context isolation.** Each subagent starts with a clean context containing only its brief. It can read 200 reviews and return a 150-word summary. The lead agent's context holds the summaries, not the reviews.
- **Parallelism.** Independent subagents run at the same time, so a wide task finishes in the time of the slowest piece rather than the sum ([Latency](info:latency)).
- **Specialization.** Each subagent gets only the tools and instructions for its piece, and can run on a different model: a cheaper one for bulk reading, the strong one for planning and synthesis.

## What it costs

The same features have a price:

- **More tokens in total.** Every subagent has its own system prompt, its own tool definitions, its own thinking, and its own turns. A multi-agent run usually uses several times the tokens of a single agent on the same question. It pays off only when the task is too wide for one context, or when parallelism matters more than cost.
- **Lost context.** A subagent knows only what's in its brief. If the lead writes "check the carrier data", the subagent doesn't know which quarter, which products, or why it matters. Many multi-agent failures are briefing failures.
- **Coordination errors.** Two subagents can duplicate work, or return results that contradict each other. The lead has to notice and reconcile.
- **Harder to debug and evaluate.** A wrong final answer could come from the plan, any subagent, or the synthesis. You need traces that show every subagent's run ([Tracing](info:tracing)), and evals for the pieces as well as the whole.
- **No shared cache.** Subagents started at the same moment don't share cached prefixes, and each one starts its own.

## When it helps, and when it doesn't

Multi-agent designs fit **breadth-first** work: many independent pieces, each needing real reading or searching, whose results can be summarized. Research across many sources, reviewing many documents, investigating many products.

They fit badly when:

- **The task is one dependent chain.** If step 3 needs step 2's details, splitting just adds handoffs. Most coding tasks and most transactions (like processing a return) are chains.
- **The task fits in one context.** If one agent can hold everything, it gets coordination for free.
- **The pieces must agree closely.** Subagents writing parts of one email, or parts of one design, produce parts that don't fit together.
- **You want a second opinion.** Adding "checker" or "critic" agents to review each answer multiplies the cost of every answer. If you need a check, prefer one in code (does each cited ID exist?) or a targeted [evaluator-optimizer](info:workflow-patterns) step whose value your eval has shown.

The returns agent from Project 2 is a single agent on purpose: one customer, one order, a short dependent chain. A multi-agent version would cost more and add failure modes without making any step better.

## A subagent is a tool

The simplest way to build one: the lead agent gets a tool, and the tool's implementation runs a whole agent loop and returns its final answer. From the lead's point of view, it's just a slow tool with a smart result.

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

type ToolImpl = (input: unknown) => Promise<string>;

// A subagent is an agent loop with its own context, tools and limits,
// that returns only its final answer.
export async function runSubagent(opts: {
  brief: string;                    // everything it needs to know: it sees nothing else
  tools: Anthropic.Tool[];
  impls: Record<string, ToolImpl>;
  model?: string;
  maxTurns?: number;
}): Promise<{ answer: string; turns: number; inputTokens: number; outputTokens: number }> {
  const messages: Anthropic.MessageParam[] = [{ role: "user", content: opts.brief }];
  let inputTokens = 0, outputTokens = 0;

  for (let turn = 1; turn <= (opts.maxTurns ?? 8); turn++) {
    const response = await client.messages.create({
      model: opts.model ?? "claude-sonnet-5-6",
      max_tokens: 8000,
      system: "You are a research subagent. Use the tools, then reply with a short, factual report. Say what you could not find.",
      tools: opts.tools,
      messages,
    });
    inputTokens += response.usage.input_tokens;
    outputTokens += response.usage.output_tokens;
    messages.push({ role: "assistant", content: response.content });

    if (response.stop_reason === "end_turn") {
      const answer = response.content.filter((b) => b.type === "text").map((b) => b.text).join("");
      return { answer, turns: turn, inputTokens, outputTokens };
    }
    if (response.stop_reason !== "tool_use") break;

    const results = await Promise.all(response.content
      .filter((b): b is Anthropic.ToolUseBlock => b.type === "tool_use")
      .map(async (call): Promise<Anthropic.ToolResultBlockParam> => {
        const impl = opts.impls[call.name];
        if (!impl) return { type: "tool_result", tool_use_id: call.id, content: `Unknown tool ${call.name}`, is_error: true };
        return { type: "tool_result", tool_use_id: call.id, content: await impl(call.input) };
      }));
    messages.push({ role: "user", content: results });
  }
  return { answer: "Subagent stopped before finishing; no reliable answer.", turns: opts.maxTurns ?? 8, inputTokens, outputTokens };
}
```

Things to notice:

- **The brief is the whole world.** The subagent starts with one user message. Everything it needs, the goal, the scope, the output format, must be in it.
- **It returns only the answer.** Its own tool calls and results stay in its `messages`, which are discarded. That's the context isolation.
- **It has its own limits.** A turn limit, and an honest answer when it hits it, so a stuck subagent can't stall or bankrupt the lead.
- **It reports its usage.** Add the subagent's tokens to the parent task's cost, or your cost per task will be wrong ([Cost and latency tracking](info:cost-latency-tracking)).
- **It runs on Sonnet by default.** The subagent mostly reads and extracts, so a cheaper model may do; check on your eval that the reports stay accurate.

Exposed to the lead agent as a tool:

```ts
import type Anthropic from "@anthropic-ai/sdk";
import { runSubagent } from "./subagent.ts";

declare const readOnlyHistoryTools: Anthropic.Tool[];
declare const readOnlyHistoryImpls: Record<string, (input: unknown) => Promise<string>>;

// What the main agent sees: one tool.
export const researchHistoryTool: Anthropic.Tool = {
  name: "research_customer_history",
  description: "Investigate a customer's past orders, returns and support tickets and report patterns relevant to a question. Slow (up to a minute). Returns a short report, not raw data.",
  input_schema: {
    type: "object",
    properties: {
      customer_email: { type: "string" },
      question: { type: "string", description: "What you need to know, e.g. 'Has this customer reported damage on earlier deliveries?'" },
    },
    required: ["customer_email", "question"],
    additionalProperties: false,
  },
};

// What runs when it's called.
export async function researchCustomerHistory(input: { customer_email: string; question: string }): Promise<string> {
  const result = await runSubagent({
    brief: `Customer: ${input.customer_email}
Question from the returns agent: ${input.question}

Look through this customer's orders, returns and tickets. Report only facts relevant to the question,
with order and ticket IDs, in at most 150 words. If there's nothing relevant, say so.`,
    tools: readOnlyHistoryTools,     // read-only, scoped to this customer
    impls: readOnlyHistoryImpls,
    maxTurns: 8,
  });
  return result.answer;
}
```

The tool's description tells the lead what it's for and what it returns. The implementation writes a careful brief: who, what question, what to report, how long, and what to say when there's nothing. The subagent's tools are read-only and scoped to one customer ([Least privilege](info:least-privilege)), so even a confused subagent can only read.

When the lead calls this tool several times in one turn, for different questions, your tool loop runs them concurrently, like any independent read-only tools.

```warn header="Untrusted content travels upward"
A subagent that reads reviews, emails or web pages can be steered by instructions hidden in them, and its report then carries that text into the lead agent's context ([Prompt injection](info:prompt-injection)). Give subagents read-only tools, treat their reports as untrusted data in the lead's prompt, and keep the lead's dangerous tools behind the same code checks as always.
```

## Writing good briefs

Most of the quality of a multi-agent system comes from the briefs the lead writes. A good brief has:

- **The objective,** and why it matters: "We're deciding whether to drop supplier X."
- **The scope:** which data, which period, which products. What *not* to look at.
- **The output format:** length, structure, and that IDs or sources must be cited.
- **What to do when stuck:** "If you can't find carrier data, say so; don't estimate."

When the lead is a model, put this checklist in its system prompt and show an example brief. Then read real briefs from traces: vague briefs show up long before wrong answers do.

## Managed options

You don't have to run the loops yourself. Claude Managed Agents can run a coordinator agent that delegates to other agents within one session. Each delegated agent runs in its own thread with its own context, model, prompt and tools, and only its report comes back to the coordinator. The trade-off is the usual one for a managed service: less code to write and operate, less direct control over each loop. The concepts in this article, briefs, scoping, budgets and when not to split, apply either way.

```smart header="Other providers"
Multi-agent patterns aren't tied to a provider. The OpenAI Agents SDK, Google's Agent Development Kit, and open-source frameworks offer handoffs between agents and agents-as-tools. The design questions are the same: does the task split into independent pieces, what does each piece need to know, and who pays for the extra tokens.
```

## Summary

- A multi-agent system is a lead agent delegating to subagents, each with its own context, tools and limits.
- It buys context isolation, parallelism and specialization; it costs more tokens, briefing failures, coordination errors and harder debugging.
- Use it for wide, breadth-first tasks with independent pieces. Don't use it for dependent chains, tasks that fit in one context, or second-opinion checkers.
- The simplest implementation is a subagent as a tool: a function that runs an agent loop on a brief and returns only the final answer.
- Write complete briefs, give subagents read-only, scoped tools, add their tokens to the task's cost, and treat their reports as untrusted.
