```ts
import type Anthropic from "@anthropic-ai/sdk";

type Tool = { readOnly: boolean; run: (input: unknown) => Promise<string> };
type Call = { id: string; name: string; input: unknown };

const sleep = (ms: number) => new Promise((r) => setTimeout(r, ms));
const log = (msg: string) => console.log(`${String(Math.round(performance.now() - t0)).padStart(4)} ms  ${msg}`);

const tools: Record<string, Tool> = {
  get_order: { readOnly: true, run: async () => { log("get_order start"); await sleep(300); return "order"; } },
  search_policy: { readOnly: true, run: async () => { log("search_policy start"); await sleep(250); return "policy"; } },
  create_return_label: { readOnly: false, run: async () => { log("create_return_label start"); await sleep(200); return "LBL-701"; } },
  issue_refund: { readOnly: false, run: async () => { log("issue_refund start"); await sleep(200); return "RF-901"; } },
};

// Read-only calls run together; calls with side effects run one at a time, in the
// order the model gave them, after the reads. Results keep the original order.
export async function runToolCalls(calls: Call[]): Promise<Anthropic.ToolResultBlockParam[]> {
  const results = new Map<string, Anthropic.ToolResultBlockParam>();
  const exec = async (call: Call) => {
    const tool = tools[call.name];
    try {
      const content = tool ? await tool.run(call.input) : `Unknown tool ${call.name}`;
      results.set(call.id, { type: "tool_result", tool_use_id: call.id, content, is_error: !tool });
    } catch (err) {
      results.set(call.id, { type: "tool_result", tool_use_id: call.id, content: String(err), is_error: true });
    }
  };
  await Promise.all(calls.filter((c) => tools[c.name]?.readOnly !== false).map(exec));
  for (const call of calls.filter((c) => tools[c.name]?.readOnly === false)) await exec(call);
  return calls.map((c) => results.get(c.id)!);
}

const t0 = performance.now();
const results = await runToolCalls([
  { id: "toolu_1", name: "create_return_label", input: {} },
  { id: "toolu_2", name: "get_order", input: {} },
  { id: "toolu_3", name: "issue_refund", input: {} },
  { id: "toolu_4", name: "search_policy", input: {} },
]);
log(`done: ${results.map((r) => `${r.tool_use_id}=${r.content}`).join(", ")}`);
```

A typical result:

```
   0 ms  get_order start
   0 ms  search_policy start
 303 ms  create_return_label start
 505 ms  issue_refund start
 708 ms  done: toolu_1=LBL-701, toolu_2=order, toolu_3=RF-901, toolu_4=policy
```

The two reads start together at 0 ms; the label starts when both have finished, and the refund only after the label. The results come back in the model's order regardless of when each finished, because they're collected in a map and returned by `calls.map`.

Running the reads first is a choice. It's safe here because none of the reads depends on a write in the same turn. If the model could ask for a write and then a read of its result in one turn (create a label, then fetch the label), run the calls strictly in order instead. The model usually spreads dependent steps over separate turns, but your code shouldn't count on it.

Whether a tool is read-only belongs in its definition, next to its code, not in a list somewhere else. That's also what [MCP tool design](info:mcp-tool-design) uses annotations such as `readOnlyHint` for; for your own tools you can trust the flag, because you wrote it.
