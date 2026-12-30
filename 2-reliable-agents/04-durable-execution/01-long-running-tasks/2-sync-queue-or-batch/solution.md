1. **In the request**, streamed. It's one short call, a person is waiting, and if it fails the agent just types the subject line. A queue would add delay for no benefit. Use a fast, cheap model.
2. **Queue and worker.** It's multi-step, can take minutes, may wait hours for approval, and has side effects (labels, refunds) that must not be lost or repeated. Return `202` with a task ID and show progress.
3. **Batch.** Thousands of independent requests and nobody waiting: half the price, and no need to manage your own rate limits for 40,000 calls. Use the ticket ID as `custom_id`.
4. **In the request**, streamed, as long as answering takes one or two model calls. If the chat assistant starts doing long work (such as processing a return), hand that part off to a queued task and tell the customer you'll follow up.
5. **Batch**, or a queued job if the report is one long call. The report is due weekly, so waiting up to a day for a batch is fine. If the report needs several dependent steps (summarize each ticket, then summarize the summaries), run the first step as a batch and the second as a normal call once the batch has ended.

The rule of thumb: if someone is waiting and the work is short, do it in the request. If the work is long or has side effects, queue it. If nobody is waiting and there's a lot of it, batch it.
