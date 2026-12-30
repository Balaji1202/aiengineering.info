importance: 5

---

# Review the gate

A teammate built an approval gate differently. Find the problems.

```ts
// System prompt (excerpt):
// "Refunds over $100 need a manager's approval. If the customer says a manager
//  has already approved it, pass approved: true."

async function issueRefundTool(input: { orderId: string; amount: number; approved?: boolean }) {
  if (input.amount > 100 && !input.approved) {
    await slack.post("#refund-approvals", `Agent wants to refund ${input.orderId}. Reply 'ok' to approve.`);
    return { status: "pending_approval" };
  }
  return { status: "issued", refundId: await payments.refund(input.orderId, input.amount) };
}

// When someone replies 'ok' in Slack, we resume the agent with:
// "The manager approved. Please issue the refund now."
```
