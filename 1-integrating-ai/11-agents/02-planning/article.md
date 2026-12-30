deep: true

---

# Planning

This deep dive builds on [The agent loop](info:agent-loop). You can skip it: the agents in this course are short enough that the model's own thinking sequences their steps. Continue with [Stopping conditions](info:stopping-conditions), and come back when an agent has to handle long tasks with many sub-goals.

The agent from [The agent loop](info:agent-loop) never wrote down a plan. For a three-step question, it didn't need to: current Claude models think before they act and between tool calls ([Thinking and effort](info:thinking-and-effort)), and that's enough to sequence a few calls.

Longer tasks are different. "Process Sam's return: he wants to send back the lamp but keep the cushions, and he was charged twice" has several sub-goals. Twenty tool calls in, an agent can lose track of what's done, repeat a step, or finish with half the job undone. And the people around the agent (the customer, a support lead, you debugging it) can't see what it intends to do.

Making the plan **explicit** helps with all of that. In this article we give the agent a plan it writes, updates, and shows.

## Three levels of planning

From least to most structure:

1. **Implicit.** The model plans in its own reasoning. Free, and fine for short tasks. Invisible to you, and gone after each response.
2. **Plan in the prompt.** Tell the model to start by writing a numbered plan in its reply text. Easy, visible in logs, but it's just text: your code can't check it or display progress.
3. **Plan as a tool.** Give the model an `update_plan` tool that takes a checklist. The plan becomes data your code holds: you can validate it, show it in a UI, store it with the task, and check it at the end.

We'll build level 3. It's the pattern coding agents use for their to-do lists.

## The plan tool

`plan.ts` defines the tool and the code that handles it:

```ts
import type Anthropic from "@anthropic-ai/sdk";

export type PlanStep = { step: string; status: "pending" | "in_progress" | "done" | "skipped" };

export const updatePlanTool: Anthropic.Tool = {
  name: "update_plan",
  description:
    "Write or rewrite your plan for the current task as a short checklist. " +
    "Call it before your first action, after finishing a step, and whenever a tool result changes what you need to do. " +
    "Send the whole list every time. Mark exactly one step in_progress while you work on it.",
  input_schema: {
    type: "object",
    properties: {
      steps: {
        type: "array",
        items: {
          type: "object",
          properties: {
            step: { type: "string", description: "One concrete action, e.g. 'Look up order A-10871'" },
            status: { type: "string", enum: ["pending", "in_progress", "done", "skipped"] },
          },
          required: ["step", "status"],
        },
      },
    },
    required: ["steps"],
  },
};

export let currentPlan: PlanStep[] = [];

export function updatePlan(input: { steps: PlanStep[] }): string {
  const steps = input.steps;
  if (steps.length === 0 || steps.length > 8) {
    throw new Error("A plan needs 1 to 8 steps. Merge small steps together.");
  }
  if (steps.filter((s) => s.status === "in_progress").length > 1) {
    throw new Error("Only one step can be in_progress at a time.");
  }
  currentPlan = steps;
  printPlan(steps);
  const done = steps.filter((s) => s.status === "done" || s.status === "skipped").length;
  return `Plan saved. ${done} of ${steps.length} steps finished.`;
}

const marks = { pending: "[ ]", in_progress: "[>]", done: "[x]", skipped: "[-]" };

function printPlan(steps: PlanStep[]): void {
  console.log("PLAN");
  for (const s of steps) console.log(`  ${marks[s.status]} ${s.step}`);
}
```

The design choices:

- **The whole list every time.** The model sends the complete plan on each update, rather than "mark step 3 done". There's no state to get out of sync, and the latest call is always the truth.
- **The tool does nothing in the outside world.** It only records the plan and confirms. Its value is in making the model write the plan down, where it, and you, can see it.
- **Rules enforced in code.** More than 8 steps, or two steps in progress at once, is an error the model must fix, just like a bad argument to any other tool. The limit nudges the model toward plans at the right level of detail.
- **The harness owns the plan.** `currentPlan` lives in your code. Here we print it; a real system would save it with the task and show it in the support UI ([Conversation vs task state](info:conversation-vs-task-state)).

## Wiring it into the loop

The loop changes in three places: the system prompt asks for a plan, `update_plan` joins the tool list, and the loop sends `update_plan` calls to `updatePlan` instead of `runTool`. `planning-agent.ts`:

```ts
import Anthropic from "@anthropic-ai/sdk";
import { tools, runTool } from "./tools.ts";
import { updatePlanTool, updatePlan, type PlanStep } from "./plan.ts";

const system = `You are a Larkspur Home support agent. Use the tools to check facts before you answer.
Plan before you act: call update_plan with your steps first, then work through them.
After each tool result, ask yourself whether the plan still fits. If it doesn't, rewrite it.`;

export async function runPlanningAgent(client: Anthropic, task: string): Promise<string> {
  const messages: Anthropic.MessageParam[] = [{ role: "user", content: task }];

  for (let turn = 1; turn <= 20; turn++) {
    const response = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 4000,
      system,
      tools: [updatePlanTool, ...tools],
      messages,
    });
    messages.push({ role: "assistant", content: response.content });

    if (response.stop_reason === "end_turn") {
      return response.content
        .filter((block) => block.type === "text")
        .map((block) => block.text)
        .join("");
    }
    if (response.stop_reason !== "tool_use") {
      throw new Error(`Agent stopped early: ${response.stop_reason}`);
    }

    const results: Anthropic.ToolResultBlockParam[] = [];
    for (const block of response.content) {
      if (block.type !== "tool_use") continue;
      try {
        const output = block.name === "update_plan"
          ? updatePlan(block.input as { steps: PlanStep[] })
          : runTool(block.name, block.input as Record<string, string>);
        if (block.name !== "update_plan") console.log(`  ${block.name}(${JSON.stringify(block.input)})`);
        results.push({ type: "tool_result", tool_use_id: block.id, content: output });
      } catch (err) {
        results.push({ type: "tool_result", tool_use_id: block.id, content: String(err), is_error: true });
      }
    }
    messages.push({ role: "user", content: results });
  }
  throw new Error("Agent did not finish in 20 turns");
}
```

`tools` and `runTool` are unchanged from [The agent loop](info:agent-loop).

## Re-planning

A plan made before any tool runs is a guess. The point of keeping it in the loop is that the agent can change it when the facts arrive. Let's ask about Sam's order:

```ts
const answer = await runPlanningAgent(
  new Anthropic(),
  "I want to return the brass lamp from order A-10871.",
);
console.log(answer);
```

A typical run:

```
PLAN
  [>] Look up order A-10871
  [ ] Count days since delivery
  [ ] Check the return policy
  [ ] Answer Sam
  get_order({"orderId":"A-10871"})
PLAN
  [x] Look up order A-10871
  [-] Count days since delivery
  [>] Check shipping times and the return policy
  [ ] Answer Sam
  search_policy({"query":"shipping"})
  search_policy({"query":"return"})
Hi Sam, your order A-10871 is still on its way: it shipped recently and hasn't been delivered yet. ...
```

The first plan assumed the order had been delivered. `get_order` said `"status": "shipped"`, so there was no delivery date to count from. The agent skipped that step, replaced the policy check with one that also covers shipping, and went on. Without the plan, you'd only see a list of tool calls and have to guess why `days_since` never ran; with it, the reasoning is on screen.

The plan and the work happened in the same response: the model sent `update_plan` and `get_order` together. That's fine, and it saves a turn. Each plan update costs some output tokens, and the plan history stays in the context, so plans pay off on long tasks and are overhead on short ones.

## Plan first, then execute

For high-stakes tasks, you can split planning from execution completely:

1. One model call produces the plan, as [structured output](info:schemas), without any tools that change anything.
2. Your code validates the plan, or shows it to a person to approve: "Create a return label for the lamp, refund $89, email Sam."
3. The agent executes the approved plan, and your code refuses actions that aren't in it.

This turns an open-ended agent back into something close to a workflow, with the model writing the workflow. It's slower and less flexible, but it lets a human approve the whole job once instead of each step ([Approvals](info:approvals)), and it puts a hard limit on what the agent can do.

```smart header="Don't over-plan"
Planning is a tool, not a ritual. For a task the model handles in two or three calls, a plan tool adds tokens and turns without improving results. Add explicit planning when you see agents lose track on long tasks, and check with an [eval](info:first-eval) that it helps.
```

## Summary

- Models plan implicitly in their reasoning; for longer tasks, make the plan explicit so the agent stays on track and people can see its intent.
- A plan tool (`update_plan`) that takes the whole checklist each time turns the plan into data your code can validate, store and show.
- Enforce plan rules in code, the same way you validate any tool input.
- Tell the model to revise the plan after tool results; the plan's value is in re-planning when the facts differ from the guess.
- For high-stakes work, plan first, have code or a human approve, then execute only the approved steps.
- Explicit planning costs tokens and turns; use it where evals show it helps.
