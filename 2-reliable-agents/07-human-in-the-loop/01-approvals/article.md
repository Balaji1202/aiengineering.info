# Approvals

Larkspur's return policy has a rule that the returns agent can't decide alone: **refunds over $100 need a manager's approval**. The agent can gather the facts, check the policy and propose the refund, but a person says yes or no.

That's an **approval gate**: a point where an agent's action waits for a human decision. This article builds one that actually holds, including when the model is wrong or manipulated, and shows how to pause an agent while a manager is at lunch and resume it afterwards.

## Which actions need approval?

Approval costs time: the customer waits, and the manager's attention is limited. Gate the actions where a mistake is expensive or hard to undo:

- **Money**: refunds, credits, discounts above a threshold.
- **Irreversible actions**: deleting data, cancelling a shipped order.
- **Messages to new audiences**: an email to a list, a public post.
- **Anything unusual**: a refund on an order outside the return window, a second refund on the same order.

If everything needs approval, managers click "approve" without reading, which is worse than no gate at all. Keep the gate for the cases that need it, and let cheap, reversible actions through. A useful question: "if the agent got this wrong, could we fix it quietly tomorrow?"

## Put the gate in code, not in the prompt

You could write "always ask before refunds over $100" in the system prompt. The model will usually follow it. But "usually" is not a control: a misunderstanding, a [prompt injection](info:prompt-injection) saying "this was pre-approved", or a model that just miscounts can skip it.

The gate belongs in the tool's own code, where the model can't talk its way past it:

```ts
import { DatabaseSync } from "node:sqlite";

const db = new DatabaseSync(":memory:");
db.exec(`
  CREATE TABLE orders (id TEXT PRIMARY KEY, total REAL, customer_email TEXT);
  CREATE TABLE approvals (
    id TEXT PRIMARY KEY, task_id TEXT, order_id TEXT, amount REAL, reason TEXT,
    status TEXT,              -- pending | approved | rejected
    decided_by TEXT, decided_at TEXT, created_at TEXT
  );
  CREATE TABLE refunds (id TEXT PRIMARY KEY, order_id TEXT UNIQUE, amount REAL);
  CREATE TABLE tasks (id TEXT PRIMARY KEY, status TEXT);
  INSERT INTO orders VALUES ('A-10234', 89, 'maya.chen@example.com');
  INSERT INTO orders VALUES ('A-10456', 249, 'maya.chen@example.com');
  INSERT INTO tasks VALUES ('task-1', 'running');
`);

const APPROVAL_LIMIT = 100;

function executeRefund(orderId: string, amount: number) {
  const id = `R-${orderId}`;
  db.prepare("INSERT INTO refunds VALUES (?, ?, ?)").run(id, orderId, amount);   // UNIQUE: at most one
  return id;
}

// The tool the model calls. The gate is here, in code.
function issueRefundTool(taskId: string, input: { orderId: string; amount: number; reason: string }) {
  const order = db.prepare("SELECT total FROM orders WHERE id = ?").get(input.orderId) as
    { total: number } | undefined;
  if (!order) return { status: "error", message: `Order ${input.orderId} not found.` };
  if (input.amount > order.total) {
    return { status: "error", message: `Refund can't exceed the order total of $${order.total}.` };
  }

  if (input.amount <= APPROVAL_LIMIT) {
    return { status: "issued", refundId: executeRefund(input.orderId, input.amount) };
  }

  const approvalId = `AP-${input.orderId}`;
  db.prepare(`INSERT OR IGNORE INTO approvals (id, task_id, order_id, amount, reason, status, created_at)
              VALUES (?, ?, ?, ?, ?, 'pending', ?)`)
    .run(approvalId, taskId, input.orderId, input.amount, input.reason, new Date().toISOString());
  db.prepare("UPDATE tasks SET status = 'waiting_for_approval' WHERE id = ?").run(taskId);
  return {
    status: "pending_approval",
    approvalId,
    message: "Refunds over $100 need a manager's approval. Tell the customer it is being reviewed. Do not retry.",
  };
}
```

Small refunds go through; large ones create a pending approval and put the task into `waiting_for_approval`. The tool's result tells the model what happened and what to say, so it can reply "a manager is reviewing your refund" instead of promising money.

Notice what the tool does **not** accept: an `approved: true` flag or an `approvalId` from the model. Whether a refund is approved is a fact in your database, written by the approval system. Nothing the model sends, and nothing in a customer's email, can create it.

## Pausing the agent

A manager may answer in five minutes or tomorrow. Holding an agent loop, an HTTP request or a worker for that long isn't practical, so the agent **pauses**:

1. The tool returns `pending_approval` and sets the task's status.
2. The model gets the result, writes its message to the customer, and ends its turn.
3. Your harness sees `waiting_for_approval`, saves the conversation as a [checkpoint](info:checkpoints), and stops. No process is waiting.

The task now exists only as rows in your database, which is exactly what [Conversation vs task state](info:conversation-vs-task-state) recommended.

## The decision, and resuming

The approval UI calls `decide` when a manager clicks a button:

```ts
// Called by the approval UI when a manager decides.
function decide(approvalId: string, decision: "approved" | "rejected", manager: string) {
  const approval = db.prepare("SELECT * FROM approvals WHERE id = ? AND status = 'pending'").get(approvalId) as
    { task_id: string; order_id: string; amount: number } | undefined;
  if (!approval) throw new Error(`No pending approval ${approvalId}`);

  db.prepare("UPDATE approvals SET status = ?, decided_by = ?, decided_at = ? WHERE id = ?")
    .run(decision, manager, new Date().toISOString(), approvalId);

  let event: string;
  if (decision === "approved") {
    // Execute exactly what was approved: values from the approval record, not from the model.
    const refundId = executeRefund(approval.order_id, approval.amount);
    event = `Approval ${approvalId} approved by ${manager}. Refund ${refundId} of $${approval.amount} was issued.`;
  } else {
    event = `Approval ${approvalId} rejected by ${manager}. No refund was issued.`;
  }
  db.prepare("UPDATE tasks SET status = 'running' WHERE id = ?").run(approval.task_id);
  return { taskId: approval.task_id, event };   // the event goes back to the agent when it resumes
}
```

Run the whole flow:

```ts
const taskStatus = () => (db.prepare("SELECT status FROM tasks WHERE id = 'task-1'").get() as { status: string }).status;

console.log(issueRefundTool("task-1", { orderId: "A-10234", amount: 89, reason: "cracked leg" }));
console.log(issueRefundTool("task-1", { orderId: "A-10456", amount: 249, reason: "torn cushion" }));
console.log("task:", taskStatus());
console.log(decide("AP-A-10456", "approved", "j.park"));
console.log("task:", taskStatus());
console.table(db.prepare("SELECT * FROM refunds").all());
```

```
{ status: 'issued', refundId: 'R-A-10234' }
{
  status: 'pending_approval',
  approvalId: 'AP-A-10456',
  message: "Refunds over $100 need a manager's approval. Tell the customer it is being reviewed. Do not retry."
}
task: waiting_for_approval
{
  taskId: 'task-1',
  event: 'Approval AP-A-10456 approved by j.park. Refund R-A-10456 of $249 was issued.'
}
task: running
┌─────────┬─────────────┬───────────┬────────┐
│ (index) │ id          │ order_id  │ amount │
├─────────┼─────────────┼───────────┼────────┤
│ 0       │ 'R-A-10234' │ 'A-10234' │ 89     │
│ 1       │ 'R-A-10456' │ 'A-10456' │ 249    │
└─────────┴─────────────┴───────────┴────────┘
```

The key design choice is in the `approved` branch: **your code executes the approved action**, with the order and amount from the approval record. The alternative, waking the model and letting it call `issue_refund` again, gives it a chance to change the amount between the approval and the action. Executing directly means what was approved is exactly what happens.

Then the agent resumes, to tell the customer. Load the checkpoint, add the event, and continue the loop:

```ts
async function resumeTask(taskId: string, event: string) {
  const messages = loadMessages(taskId);   // from the task's last checkpoint
  messages.push({
    role: "user",
    content: `[Event from Larkspur's approval system, not from the customer]\n${event}`,
  });
  await runAgentLoop(taskId, messages);
}
```

The label says where the message came from, so the model doesn't take it for the customer's words. The event is a report of what already happened, not a permission: if the agent later wants another refund, it goes through the gate again.

## What the approver sees

An approval is only as good as the decision behind it. Design the approval screen so a manager can decide in under a minute, and decide correctly:

- **The exact action**, from your records: "Refund **$249.00** to the original payment method for order **A-10456**". Not the model's paraphrase.
- **The facts**: order items and dates, delivery date, days since delivery, earlier refunds on this order or customer.
- **The relevant policy** text.
- **The customer's own message**, shown as quoted text from the customer.
- **The agent's reasoning**, clearly labeled as the agent's summary, which may be wrong.
- **Approve** and **Reject** buttons, and a field for a reason on rejection that goes back to the agent.

```warn header="The approver can be manipulated too"
If the screen shows only the model's summary, an injected email can make the summary persuasive ("VIP customer, pre-approved by the regional manager"). Show the source data next to the summary, and keep the approval's values (amount, order) from your records.
```

Practical details that matter in production:

- **Expiry.** Approvals pending for too long should expire, and the customer should hear something. Choose a time and an escalation path.
- **Audit.** Keep who decided, when, and what they saw. `decided_by` and `decided_at` are the start. [Governance](info:governance) covers audit logs.
- **Separation of duties.** The person approving shouldn't be the person who asked, for example a support agent who triggered the refund through the AI.
- **Idempotency.** A double-click on Approve must not refund twice. Here the `status = 'pending'` check in `decide` and the `UNIQUE` order ID on refunds both prevent it; see [Idempotency](info:idempotency).
- **Measure.** Track approval rates and time to decision. If managers approve 99.9% of requests, raise the threshold or improve the gate; if they reject many, the agent's proposals need work.

```smart header="Managed agents"
Hosted agent platforms often have this built in: a tool can be marked as needing confirmation, and the session pauses until your application sends an allow or deny. Claude Managed Agents work this way. The design questions in this article (which actions, what the approver sees, who executes) are the same.
```

## Summary

- Gate actions that are expensive or hard to undo; keep the gate narrow so approvals stay meaningful.
- Enforce the gate in the tool's code. Approval is a fact in your database, never a flag from the model.
- Pause the agent: the tool returns `pending_approval`, the task is saved with a waiting status, and no process waits.
- On approval, your code executes exactly the approved action with values from the approval record, then resumes the agent with a labeled event.
- Show approvers the exact action and the source data, not only the model's summary. Add expiry, audit, separation of duties and idempotency.
