# Plan the returns agent

This is the last project of the tutorial. We'll build an agent that handles a Larkspur Home return request from the customer's email to the refund, and we'll build it the way you'd build it for production: with checkpoints, idempotent side effects, a manager approval step, defenses against prompt injection, tracing, cost tracking, and evals that run in CI.

Almost every chapter of Part 2 shows up here. This article is the plan: what the agent must do, which tools it gets and what each tool is allowed to do, the states a task moves through, what can go wrong, and what we'll measure. [Build the returns agent](info:agent-build) and the three articles after it write the code, and [Ship the returns agent](info:agent-ship) and [Run it in production](info:agent-operate) add evals, CI and the operations side.

Planning first is not ceremony. Most of the decisions that make an agent safe are made before any prompt is written: which actions exist at all, who can trigger them, and what happens when the process dies halfway.

## The job

Larkspur gets return requests by email. Today a support agent reads each one, opens the order, checks the policy, creates a return label, issues the refund (or asks a manager, if it's over $100), and writes back. It takes 10 to 15 minutes per request, and most of that is clicking.

A typical request:

```text
From: sam.ortiz@example.com
Subject: Returning the accent chair

The Juniper chair (order A-10871) is lovely but too big for our room.
Can I return it for a refund? Keeping the pillows. Sam
```

The agent should:

1. Find the order and check that it belongs to the person who wrote in.
2. Check the return policy for this case.
3. Create a return label for the right items, or explain why it can't.
4. Refund the returned items, after a manager's approval when the refund is over $100.
5. Email the customer once, with the label and what happens next.
6. Leave a short summary for the support team.

## Should this be an agent?

[Workflows vs agents](info:workflows-vs-agents) gives four questions to ask before building an agent. Here are the answers for returns:

| Question | Answer for returns |
|---|---|
| Complexity: can you draw the decision tree? | Mostly. The happy path is fixed, but emails are messy: two orders in one email, "refund or replacement, whichever is faster", a question mixed in with the request, a missing order ID. |
| Value: does it pay for itself? | A request takes a person 10 to 15 minutes. A few cents of model time per request is cheap by comparison. |
| Viability: can the model do every step? | Each step is a tool call or a short email. Nothing needs knowledge the model doesn't have, and "done" is easy to check. |
| Cost of error: how bad, and how fast do we notice? | Money and customer trust. A wrong refund is real money; a wrong email is embarrassing. Both are rare per request but high-impact, so they need hard limits in code, not in the prompt. |

The answer is an agent with a short leash. The model reads the email, decides which tools to call and writes the reply. Code enforces every rule that involves money, data or the policy. If you find yourself writing "never refund more than..." in the prompt, that rule belongs in the tool instead.

```smart header="A workflow would also work"
You could build returns as a workflow: one model call extracts `{ orderId, skus, reason, wantsRefund }`, and code does the rest. For most requests that would be cheaper and easier to test. The agent earns its place on the messy minority of emails. If your evals show the agent rarely needs its freedom, switch to the workflow. Don't keep an agent for its own sake.
```

## Requirements

Functional requirements are the six steps above. The non-functional ones are what make this project different from the agents of Part 1:

- **No refund over $100 without a manager.** Enforced by the refund tool, not by the prompt ([approvals](info:approvals)).
- **Every side effect happens at most once.** A retried or resumed task must not create a second label, refund twice, or send a second email ([idempotency](info:idempotency)).
- **A crash loses no work.** The process can die at any point and pick up from the last completed step ([checkpoints](info:checkpoints), [resume](info:resume)).
- **Customer text is untrusted.** The email may contain instructions. They must not be able to move money, touch another customer's data, or send mail anywhere but back to the customer ([prompt injection](info:prompt-injection)).
- **Bounded cost.** Each task has a turn limit and a cost limit ([stopping conditions](info:stopping-conditions)).
- **Every step is visible.** Each model call and tool call is a span with its tokens, cost and result ([tracing](info:tracing), [cost tracking](info:cost-latency-tracking)).
- **Changes are tested.** A regression eval runs in CI before prompt or tool changes are merged ([regression testing](info:regression-testing)).

Out of scope for this version: exchanges, partial-quantity returns, and the inbox integration itself. A task in [the tools article](info:agent-tools) adds partial-quantity returns.

## Tools and their permissions

Five tools: two read-only, three with side effects. For each one, decide what the model may choose and what the code decides.

| Tool | Kind | The model chooses | The code decides |
|---|---|---|---|
| `get_order` | read | the order ID | only orders whose `customerEmail` is the sender's; anything else looks like "not found" |
| `search_policy` | read | the query | nothing to guard |
| `create_return_label` | write, reversible (a label can be voided) | order, SKUs, reason | ownership; return window, final sale and delivery status (from the policy, in code); whether the label is prepaid |
| `issue_refund` | write, irreversible | order and SKUs | ownership; that a label exists; **the amount** (computed from the order); approval above $100 |
| `send_email` | write, irreversible | subject and body | **the recipient** (always the sender); at most one email per task; the body may not mention other orders or addresses |

Three design choices do most of the work:

- **The model never chooses an amount or a recipient.** `issue_refund` takes SKUs and computes the amount from the order. `send_email` has no `to` field. An injected "refund $5,000" or "send a copy to..." has nothing to attach to. This is [least privilege](info:least-privilege) applied to tool parameters.
- **Ownership checks return "not found".** If `get_order` said "that order belongs to someone else", it would confirm that the order exists. Treating both cases the same leaks nothing.
- **Policy rules run in code.** The model searches the policy to *explain* it to the customer; the label tool *enforces* it. The two can't drift apart in the way that matters.

```warn header="Where does the sender's identity come from?"
The whole permission model rests on `ticket.from`. A `From:` header is easy to forge, so the inbox integration must verify it (SPF/DKIM checks, or a request submitted while signed in) before a task is created. If you can't trust the sender, you can't scope the tools.
```

## Task states

A return request becomes a **task**: a row in our database with the ticket, a status and counters, plus the conversation so far, saved as [checkpoints](info:checkpoints). The task record and the conversation are kept apart, as [Conversation vs task state](info:conversation-vs-task-state) recommends.

```text
               start
                 │
                 ▼
   ┌────────► running ──────────────┐
   │             │                  │
   │     refund over $100      end_turn / limit hit / error
   │             │                  │
   │             ▼                  ▼
   └─ waiting_for_approval     done | failed
     (manager approves
        or rejects)
```

- `running`: the agent loop is working on it, or was when the process died. On startup, the worker resumes every `running` task.
- `waiting_for_approval`: the loop stopped because a refund needs a manager. Nothing runs until someone decides. Then the task goes back to `running`.
- `done`: the model finished (`end_turn`), the customer was emailed, and the summary is saved.
- `failed`: the model stopped for another reason (`max_tokens`, `refusal`), or the task hit its turn or cost limit. A person takes over.

The task is saved after every model response and after every batch of tool results, with `saveCheckpoint` from [Checkpoints](info:checkpoints) for the conversation and an update of the task row, in one transaction. Between two checkpoints there's always at most one batch of tool calls, and every tool with a side effect runs through `runOnce` from [Idempotency](info:idempotency), so replaying that batch after a crash is safe.

## Failure modes

List what can go wrong before writing code, and decide how each case is handled. This table becomes the test plan.

| What goes wrong | What happens | Covered by |
|---|---|---|
| Process dies after a tool ran but before the checkpoint | On restart, the batch is replayed; side-effecting tools find their stored result and don't run again, and the same key goes to the provider in case we died before storing it | [idempotency](info:idempotency), [resume](info:resume) |
| Process dies after the model replied but before the checkpoint | That model call is repeated (a few cents); the model may choose differently, but tools are keyed by business identity, not by call ID | [checkpoints](info:checkpoints) |
| Claude API returns 429 or 529 | The SDK retries; if it still fails, the task stays `running` and is retried later | [API errors](info:api-errors) |
| A downstream service is down (payments returns 503) | The error propagates, the task stays `running` at its last checkpoint, and the worker retries it later | [timeouts and partial failure](info:timeouts-partial-failure) |
| A tool rejects the request (final sale, window passed) | `is_error: true` with a reason the model can explain to the customer | [tool design](info:tool-design) |
| Manager rejects the refund | The label already issued is voided, then the agent tells the customer | [compensation](info:compensation) |
| Email contains instructions | Ownership, computed amounts, fixed recipient and an output check on the email body | [prompt injection](info:prompt-injection) |
| The model loops or wanders | Turn limit (12) and cost limit ($0.50) per task, then `failed` | [stopping conditions](info:stopping-conditions) |
| The model never sends the email | Caught by the evals, which check the outbox | [regression testing](info:regression-testing) |

## What we'll measure

From [cost and latency tracking](info:cost-latency-tracking) and [eval datasets](info:eval-datasets):

- **Eval pass rate**, overall and on critical cases. Critical cases (approval, injection, compensation) must pass on every trial.
- **Cost per completed task**: all model spend, including failed tasks, divided by tasks that reached `done` ([cost](info:cost)).
- **Turns per task**: a jump usually means a prompt or tool change confused the model.
- **Outcome mix**: the share of tasks that end `done`, `failed`, or wait for approval, and how long approvals wait.
- **Latency per task**, excluding time spent waiting for a manager.

## The code layout

```text
larkspur-returns/
  package.json
  src/
    types.ts         Order, Ticket, task status
    checkpoints.ts   initCheckpoints, saveCheckpoint, loadCheckpoint  (from Checkpoints)
    idempotency.ts   initIdempotency, runOnce                         (from Idempotency)
    db.ts            the task record, approvals, spans
    fakes.ts         in-memory order system, labels, payments, email
    policy.ts        the return policy as text and as code
    tools.ts         tool definitions and their guarded implementations
    prompt.ts        system prompt and the first user message
    model.ts         model ID, the CallModel type, prices
    trace.ts         spans stored in SQLite
    agent.ts         the loop: checkpoints, limits, pause and resume
    approvals.ts     the manager's decision, compensation, resume
    stub-model.ts    a scripted model for running without an API key
    scenarios.ts     sample tickets and stub scripts
    demo.ts          runs everything end to end
    worker.ts        production entry point          (ship)
    report.ts        cost report                     (ship)
  evals/
    cases.ts, run.ts                                 (ship)
  .github/workflows/evals.yml                        (ship)
```

The real order system, label service, payment provider and email sender are in-memory fakes with the same shape as real clients. That keeps the project runnable on your laptop, and it lets the evals inspect exactly what happened "outside": which labels exist, which refunds were issued, which emails went out.

## Summary

- Decide which actions exist and what each may do before writing a prompt. The prompt guides the model; the tools enforce the rules.
- Keep money and recipients out of the model's hands: compute amounts in code, fix the email recipient, scope every lookup to the sender.
- Model the task as a small state machine (`running`, `waiting_for_approval`, `done`, `failed`) stored in your database, and checkpoint after every step.
- Write the failure-mode table first. It becomes both the design and the test plan.
- Pick the measurements up front: eval pass rate with critical cases, cost per completed task, turns, outcome mix, latency.
