Add a `note` column to the `approvals` table, then:

```ts
// Called by the approval UI when a manager decides.
function decide(approvalId: string, decision: "approved" | "rejected", manager: string, note = "") {
  const approval = db.prepare("SELECT * FROM approvals WHERE id = ? AND status = 'pending'").get(approvalId) as
    { task_id: string; order_id: string; amount: number } | undefined;
  if (!approval) throw new Error(`No pending approval ${approvalId}`);
  if (decision === "rejected" && note.trim() === "") {
    throw new Error("A rejection needs a reason");
  }

  db.prepare("UPDATE approvals SET status = ?, decided_by = ?, decided_at = ?, note = ? WHERE id = ?")
    .run(decision, manager, new Date().toISOString(), note, approvalId);

  let event: string;
  if (decision === "approved") {
    const refundId = executeRefund(approval.order_id, approval.amount);
    event = `Approval ${approvalId} approved by ${manager}. Refund ${refundId} of $${approval.amount} was issued.`;
  } else {
    event = `Approval ${approvalId} rejected by ${manager}. Reason: ${note} No refund was issued.`;
  }
  db.prepare("UPDATE tasks SET status = 'running' WHERE id = ?").run(approval.task_id);
  return { taskId: approval.task_id, event };
}

// Run every few minutes from a scheduler.
function expirePending(now: Date, maxAgeHours: number) {
  const cutoff = new Date(now.getTime() - maxAgeHours * 3600_000).toISOString();
  const expired = db.prepare("SELECT id, task_id FROM approvals WHERE status = 'pending' AND created_at < ?")
    .all(cutoff) as { id: string; task_id: string }[];

  return expired.map((a) => {
    db.prepare("UPDATE approvals SET status = 'expired', decided_at = ? WHERE id = ?")
      .run(now.toISOString(), a.id);
    db.prepare("UPDATE tasks SET status = 'running' WHERE id = ?").run(a.task_id);
    return {
      taskId: a.task_id,
      event: `Approval ${a.id} expired after ${maxAgeHours} hours without a decision. No refund was issued. ` +
        "Tell the customer a team member will contact them, and escalate the task.",
    };
  });
}

```

The test:

```ts
issueRefundTool("task-1", { orderId: "A-10456", amount: 249, reason: "torn cushion" });
console.log(decide("AP-A-10456", "rejected", "j.park", "Photo shows wear, not shipping damage; offer a repair kit."));

db.exec("INSERT INTO orders VALUES ('A-10500', 640, 'sam.ortiz@example.com'); INSERT INTO tasks VALUES ('task-2', 'running');");
issueRefundTool("task-2", { orderId: "A-10500", amount: 640, reason: "wrong color" });
const in30h = new Date(Date.now() + 30 * 3600_000);
console.log(expirePending(in30h, 24));
```

```
{
  taskId: 'task-1',
  event: 'Approval AP-A-10456 rejected by j.park. Reason: Photo shows wear, not shipping damage; offer a repair kit. No refund was issued.'
}
[
  {
    taskId: 'task-2',
    event: 'Approval AP-A-10500 expired after 24 hours without a decision. No refund was issued. Tell the customer a team member will contact them, and escalate the task.'
  }
]
```

Why each piece matters:

- **The required reason** gives the agent something true to tell the customer, instead of a bare "no", and gives you data: a pile of rejections with the same reason shows what the agent should learn to handle or what the policy should say.
- **Expiry** turns "waiting forever" into a decision your system makes. Without it, a forgotten approval leaves a customer with no answer, and nothing in your dashboards shows it. The expired task doesn't silently retry the refund; it goes to a person ([Escalation](info:escalation)).
- The `status = 'pending'` filter in both functions means a manager can't approve an approval that has already expired, and the expiry job can't expire one that was just decided.
