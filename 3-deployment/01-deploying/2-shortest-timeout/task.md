importance: 3

---

# Which timeout fires first?

Larkspur deploys a "draft reply" endpoint like this:

- The browser calls it through a load balancer with a 60-second idle timeout.
- It runs on a serverless platform with a 5-minute maximum run time.
- It calls `client.messages.create` (not streaming) with the SDK's default settings.
- With high effort on long tickets, the model sometimes takes 90 seconds to finish.

What does the user see on those slow requests, and why? What are two different ways to fix it, and which would you choose?
