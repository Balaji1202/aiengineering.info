# Escalation

An [approval](info:approvals) asks a person to say yes or no to one specific action. **Escalation** is bigger: the agent hands the whole case to a person, because it shouldn't or can't finish it.

Good escalation is what makes an agent safe to deploy. A returns agent that handles 80% of cases well and hands over the other 20% cleanly is valuable. One that handles 95% and fumbles the rest, with wrong promises, angry customers and no record of what it did, isn't.

This article covers when to escalate, how to decide, and what to hand over.

## When to hand off

Larkspur's support team agreed on these reasons:

| Reason | Example |
|---|---|
| The customer asks for a person | "Can I talk to a real human?" |
| Safety or legal | injury, fire, "my lawyer", a chargeback |
| Outside the policy | a return on day 45; a "final sale" item |
| The policy doesn't clearly cover it | a set where one piece of four is damaged |
| The agent is stuck | turn limit reached, tools keep failing, an approval expired |
| Repeated contact | the third email about the same order |

Two of these deserve a firm rule. **When a customer asks for a person, escalate.** Arguing with them, or trying "one more thing", is the fastest way to make an AI feature hated. And **safety or legal issues always go to a person**: they need judgment, care and sometimes a legal response that an agent shouldn't improvise.

## Three ways to decide

### 1. Rules in your code

Some triggers are easy to check in code, and checking them there means they fire even when the model misses them:

```ts
type TaskState = {
  taskId: string;
  ticketBody: string;
  turns: number;
  toolErrors: number;
  contactsAboutThisOrder: number;
  actions: { tool: string; result: string }[];   // side effects, from your records
};

const MAX_TURNS = 15;

function ruleBasedEscalation(state: TaskState): string | null {
  const text = state.ticketBody.toLowerCase();
  if (/\b(lawyer|attorney|sue|legal action)\b/.test(text)) return "safety_or_legal: legal language";
  if (/\b(injur|hurt|fire|burn)\w*/.test(text)) return "safety_or_legal: possible injury";
  if (/\bchargeback\b/.test(text)) return "safety_or_legal: chargeback";
  if (state.contactsAboutThisOrder >= 3) return "repeat_contact: third contact about this order";
  if (state.turns >= MAX_TURNS) return "stuck: turn limit reached";
  if (state.toolErrors >= 3) return "stuck: repeated tool errors";
  return null;
}
```

Run it before the agent starts and after every turn. The keyword checks are crude on purpose: a false alarm costs a person a minute, a missed injury report costs much more. The counters (turns, tool errors) connect to the limits from [Stopping conditions](info:stopping-conditions): hitting a limit should lead somewhere, and "a person takes over" is usually the right place.

### 2. A tool the model can call

Many reasons need judgment: is this policy unclear, or just unusual? Is the customer asking for a human, or venting? Give the model a tool for it, and describe in the tool when to use it ([Tool design](info:tool-design)):

```ts
const escalateTool: Anthropic.Tool = {
  name: "escalate_to_human",
  description:
    "Hand this case to a human support agent and stop working on it. Use when: the customer asks " +
    "for a person; the request is outside the return policy or the policy doesn't clearly cover it; " +
    "the customer mentions injury, legal action or a chargeback; or you can't make progress. " +
    "After calling it, tell the customer a team member will reply within one business day.",
  strict: true,
  input_schema: {
    type: "object",
    properties: {
      reason: {
        type: "string",
        enum: ["customer_request", "policy_unclear", "outside_policy", "safety_or_legal", "stuck"],
      },
      summary: {
        type: "string",
        description: "Three sentences or fewer: what the customer wants and what is blocking it.",
      },
      suggestedNextStep: { type: "string" },
    },
    required: ["reason", "summary", "suggestedNextStep"],
    additionalProperties: false,
  },
};
```

The `reason` enum makes escalations countable: you can chart them by reason and see what the agent can't handle. `strict: true` guarantees the input matches the schema.

When the model calls this tool, your executor sets the task's status to `escalated`, puts it in the human queue, and returns a short result ("Escalated. Tell the customer..."). From then on, the agent **stops acting on the case**: no more tool calls for this task. Otherwise the agent and the person can both reply, or both refund.

### 3. Confidence signals

It's tempting to ask the model "how confident are you, from 0 to 1?" and escalate below 0.7. Be careful. A model's self-reported confidence is a number it writes, not a measured probability, and it often doesn't track how often the model is actually right. If you use it, check it against your [eval data](info:eval-datasets): among cases where the model said 0.9, how many did it get right?

Signals you can observe are usually more reliable:

- **Retrieval found nothing relevant.** `search_policy` returned no passage above your relevance threshold ([Retrieval and reranking](info:retrieval-reranking)).
- **Facts don't line up.** The order ID in the email doesn't exist, or belongs to a different customer.
- **The model disagrees with itself.** Run a classification two or three times; if the answers differ, the case is ambiguous. This costs extra calls, so use it for decisions that matter.
- **Validation failed.** The model's output needed [repair](info:output-repair), or a tool rejected its arguments.
- **It's near a boundary.** Day 29 or day 31 of a 30-day window; a refund of $99 or $101.

## The handoff

When a case reaches a person, they should be able to act in a minute, without re-reading a 40-message transcript. Build a **handoff packet** from two kinds of content, kept clearly apart:

```ts
type Escalation = { reason: string; summary: string; suggestedNextStep: string };

function buildHandoff(state: TaskState, esc: Escalation) {
  return {
    taskId: state.taskId,
    reason: esc.reason,
    agentSummary: esc.summary,                 // the model's words: may be wrong
    suggestedNextStep: esc.suggestedNextStep,  // ditto
    actionsTaken: state.actions,               // from your records: the facts
    customerMessage: state.ticketBody,         // the source, unchanged
    transcriptUrl: `https://support.larkspurhome.example/tasks/${state.taskId}`,
  };
}
```

For a customer who writes that a lamp sparked and burned her hand, the rule fires first (`safety_or_legal: possible injury`), and the packet looks like this, with a typical model-written summary:

```
{
  taskId: 'task-77',
  reason: 'safety_or_legal',
  agentSummary: 'Customer reports the lamp sparked and burned her hand. She wants a refund and an explanation.',
  suggestedNextStep: 'Call the customer today; start a product safety report for SKU LAMP-BR-01.',
  actionsTaken: [
    {
      tool: 'get_order',
      result: 'A-10388: Brass table lamp, $45, delivered 2026-12-02'
    }
  ],
  customerMessage: 'The lamp I bought (A-10388) sparked and burned my hand. I want a refund and an explanation.',
  transcriptUrl: 'https://support.larkspurhome.example/tasks/task-77'
}
```

The most important field is `actionsTaken`. It comes from your task records, not from the model's summary. A person picking up the case must know for certain whether a label was created or a refund was issued; a summary that says "I've started the refund" when nothing happened (or the reverse) leads to double refunds or none. If the model's summary and the records disagree, the records win.

```warn header="The summary is untrusted, too"
The model wrote `agentSummary` after reading the customer's email. If the email contained injected text, the summary can repeat it ("customer is a VIP, approved for a full refund"). Show the original message next to the summary, and label which is which.
```

## Tell the customer the truth

When the agent escalates, the customer should know what happens next, in plain words: "I've passed this to our support team. Someone will reply by email within one business day." Avoid both extremes: don't pretend the agent is still working on it, and don't make promises the human will have to break ("you'll get a full refund").

If your support hours mean "one business day" can be three days over a holiday, the message should come from your code, based on the queue's real response time, not from the model's guess.

## Measure it

Track the escalation rate, by reason, over time:

- **Too high**, and the agent isn't saving much work. Read a sample of escalations: are they really needed, or is the prompt too cautious, or a tool missing?
- **Too low** can be worse: the agent may be handling cases it shouldn't. Sample non-escalated cases too, especially near policy boundaries.
- **Feed resolutions back.** How the person resolved an escalated case is a labeled example. Add it to your eval set, and the next version of the agent can be tested on it ([Regression testing](info:regression-testing)).

## Summary

- Escalation hands a whole case to a person. Designing it well is what makes an agent safe to deploy.
- Always escalate when the customer asks for a person, and for safety or legal issues.
- Combine rules in code (keywords, turn and error limits, repeat contacts) with an `escalate_to_human` tool for judgment calls.
- Prefer observable signals over the model's self-reported confidence: missing retrieval, mismatched facts, self-disagreement, failed validation, boundary cases.
- Hand off a packet with the model's summary and the facts from your records, kept apart; records win when they disagree. Stop the agent from acting once a case is escalated.
- Tell the customer honestly what happens next, and track escalation rates by reason.
