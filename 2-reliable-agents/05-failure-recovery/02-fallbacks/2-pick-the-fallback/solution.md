1. **Fall back to another model.** An overload is about capacity on that model, and another model may have room. Log that the fallback served the request.

2. **Don't fall back.** The request itself is wrong; every model will reject it. Throw, alert, and fix the schema. A fallback would only hide the bug.

3. **Server-side refusal fallback, and investigate.** Don't resend the same request to the same model. Add `betas: ["server-side-fallback-2026-07-01"]` and `fallbacks: "default"` so a declined request is re-run on a fallback model in the same call. Because the ticket looks ordinary, also read it: customer text that steers the model somewhere odd is a sign of [prompt injection](info:prompt-injection). Don't use any partial content from the refused response.

4. **Degraded mode, usually a human.** The whole chain declined. Don't retry. Route the ticket to a person ([Escalation](info:escalation)), with the refusal category from `stop_details` if there is one.

5. **Degraded mode.** No model is available. For the returns agent, that means: acknowledge the customer's message, queue the task, and let it resume (or a person take it) when the service recovers. A circuit breaker (previous task) stops each request from waiting on the dead models first.

6. **Don't fall back.** Bad credentials fail on every model. This is an operations problem: alert someone. Degrading gracefully for customers (a holding message) is fine, but don't retry in a loop.
