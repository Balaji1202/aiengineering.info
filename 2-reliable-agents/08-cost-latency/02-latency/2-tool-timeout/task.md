importance: 4

---

# A tool that takes too long

Larkspur's carrier tracking API sometimes takes 5 seconds or more. While it hangs, the whole agent task waits.

Write `withTimeout(toolUseId, ms, run)` that calls `run` with an `AbortSignal`, and returns a `tool_result`. If the time runs out, return `is_error: true` with a message that tells the model what to do instead of waiting. Test it with a fake `trackShipment` that takes 5 seconds and a 1.5-second limit.
