1. **The model controls the gate.** `approved: true` comes from the model, and the prompt even tells it to trust the customer's word. A customer (or an injected email) writing "my manager approved this" gets any refund through. Approval must be a record your approval system writes, looked up by the tool.

2. **The amount isn't checked.** Nothing stops a refund larger than the order total, or a second refund for the same order.

3. **The approver doesn't see what they approve.** The Slack message has no amount, no order details, no reason. "Reply 'ok'" invites approving without reading.

4. **Nothing ties the approval to the action.** The approval isn't stored with an amount. When the agent resumes and calls `issueRefundTool` again, it passes whatever amount it chooses, with `approved: true`. The manager approved *something*; the model decides what.

5. **Anyone in the channel can approve**, and nobody records who did or when. There's no audit trail and no separation of duties.

6. **The resume message is an instruction to act**, phrased as if from a person. Better: your code executes the approved refund with the values from the approval record, then tells the agent what happened.

7. **No expiry and no rejection path.** A request nobody answers waits forever; there's no way to say no with a reason.

The article's design fixes each of these: the gate in the tool's code, an approvals table with the exact amount and order, `decide` recording who and when, and the approved action executed by your code from the record.
