```ts
import type Anthropic from "@anthropic-ai/sdk";

const sleep = (ms: number, signal?: AbortSignal) => new Promise<void>((resolve, reject) => {
  const timer = setTimeout(resolve, ms);
  signal?.addEventListener("abort", () => { clearTimeout(timer); reject(signal.reason); });
});

// A slow carrier API: takes 5 seconds today.
async function trackShipment(orderId: string, signal: AbortSignal): Promise<string> {
  await sleep(5_000, signal);
  return `${orderId}: in transit`;
}

export async function withTimeout(
  toolUseId: string, ms: number, run: (signal: AbortSignal) => Promise<string>,
): Promise<Anthropic.ToolResultBlockParam> {
  try {
    const content = await run(AbortSignal.timeout(ms));
    return { type: "tool_result", tool_use_id: toolUseId, content };
  } catch (err) {
    const timedOut = err instanceof DOMException && err.name === "TimeoutError";
    return {
      type: "tool_result", tool_use_id: toolUseId, is_error: true,
      content: timedOut
        ? `The tracking service didn't answer within ${ms / 1000} s. Tell the customer you'll follow up; don't retry now.`
        : `Tracking failed: ${String(err)}`,
    };
  }
}

const start = performance.now();
console.log(await withTimeout("toolu_1", 1_500, (signal) => trackShipment("A-10234", signal)));
console.log(`took ${Math.round(performance.now() - start)} ms`);
```

```
{
  type: 'tool_result',
  tool_use_id: 'toolu_1',
  is_error: true,
  content: "The tracking service didn't answer within 1.5 s. Tell the customer you'll follow up; don't retry now."
}
took 1505 ms
```

`AbortSignal.timeout(ms)` aborts after the limit, with a `DOMException` named `TimeoutError` as the reason. Passing the signal into the tool matters: the fake `sleep` stops its timer when aborted, and a real tool would pass the signal to `fetch`, so the HTTP request is cancelled instead of running on in the background ([Timeouts and partial failure](info:timeouts-partial-failure)).

The error message is written for the model: what happened and what to do next. "Don't retry now" keeps the agent from spending three more turns calling a service that's down. The p95 of the task is now bounded by the limit you chose, not by the carrier.
