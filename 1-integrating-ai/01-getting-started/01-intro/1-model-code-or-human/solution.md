1. **Model.** Understanding free-form text is what LLMs are good at, and rules can't cover every way customers phrase things.
2. **Model**, checked by **code.** The model finds the ID in messy text; code then validates the format (`A-` followed by five digits) and that the order exists.
3. **Code.** A database query. The model may *ask* for it through a [tool](info:tools), but code runs it.
4. **Code.** Date arithmetic must be exact ([Limits and choosing a model](info:model-limits)).
5. **Code.** A business rule with a threshold. It must hold no matter what the email says.
6. **Human.** Refunds over $100 need a manager's approval. The system prepares everything and asks ([Approvals](info:approvals)).
7. **Model.** Writing a clear, kind reply from facts it was given. Often reviewed by a human before sending, at least at first.
8. **Code**, and only after step 6. An irreversible action with real money, done by code with an idempotency key so a retry can't refund twice ([Idempotency](info:idempotency)).

The pattern you'll see throughout the course: the model handles **language and judgment** (understanding, extracting, writing, choosing the next step), code handles **facts, rules and actions**, and humans handle **decisions with real consequences**. Most of an AI engineer's work is drawing those lines well and enforcing them.
