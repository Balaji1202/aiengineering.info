importance: 3

---

# Tell the customer we're on it

When a refund waits for a manager, the customer hears nothing until the manager decides. That might be a day.

When a task enters `waiting_for_approval`, send the customer a short acknowledgment: their request was received and a refund needs a quick review. Requirements:

- The acknowledgment is sent by code, not by the model, with fixed wording.
- It's sent at most once per task, even if the task is resumed several times while it's still pending.
- The model's own final email still goes out at the end.

What does this change break in the evals of [Ship the returns agent](info:agent-ship)?
