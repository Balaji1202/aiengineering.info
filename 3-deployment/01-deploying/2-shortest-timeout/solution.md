The user sees an error, typically a `504 Gateway Timeout` from the load balancer, after 60 seconds.

The endpoint sends nothing until the whole reply is ready, so the connection between the load balancer and your service is idle for the entire 90 seconds. The load balancer's 60-second idle timeout is the shortest limit on the path, so it fires first. The serverless limit (5 minutes) and the SDK's timeout (10 minutes) are never reached.

Worse, your function may keep running after the load balancer gave up: it finishes the model call, and you pay for a reply that nobody receives.

Two fixes:

1. **Stream the response** ([Streaming](info:streaming)), forwarding tokens to the browser as server-sent events, with heartbeats while the model is thinking. Data flows within seconds, so the idle timer keeps resetting, and the user sees the draft appear as it's written. Abort the model request when the client disconnects.
2. **Make it a job.** Return `202 Accepted` with a job ID, generate the draft in a worker, and let the browser poll or subscribe for the result ([Long-running tasks](info:long-running-tasks)).

For a support agent waiting at their desk for a draft, streaming is the better choice: it fixes the timeout *and* makes the feature feel faster. Raising the load balancer's idle timeout to 120 seconds would also "work", until a ticket takes 130 seconds.
