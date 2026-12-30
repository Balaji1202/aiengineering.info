importance: 5

---

# What happens on resume?

The returns agent in the article asks for two tools in one turn: `create_return_label` and `send_email` (to send Maya the label). The process crashes at each point below. For each one, say what the resumed agent does: does it call the model again, which tools run again, and does Maya get a duplicate label or email?

1. During the model call that asks for the two tools.
2. Right after the checkpoint with the model's answer is saved, before any tool runs.
3. After `create_return_label` returned and `runOnce` saved its result, before `send_email` started.
4. Inside `send_email`: the email service accepted the message, but the process crashed before `runOnce` saved the result.
