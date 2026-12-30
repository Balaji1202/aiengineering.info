```ts
import { test, before, after } from "node:test";
import assert from "node:assert/strict";
import { Client, InMemoryTransport } from "@modelcontextprotocol/client";
import { serveStdio } from "@modelcontextprotocol/server/stdio";
import { createServer } from "./server.ts";

const client = new Client(
  { name: "larkspur-tests", version: "1.0.0" },
  { versionNegotiation: { mode: "auto" } },
);

before(async () => {
  const [clientSide, serverSide] = InMemoryTransport.createLinkedPair();
  serveStdio(createServer, { transport: serverSide });
  await client.connect(clientSide);
});

after(async () => {
  await client.close();
});

test("lists both tools", async () => {
  const { tools } = await client.listTools();
  assert.deepEqual(tools.map((t) => t.name).sort(), ["find_orders_by_email", "get_order"]);
});

test("get_order returns structured data without the email", async () => {
  const result = await client.callTool({ name: "get_order", arguments: { orderId: "A-10234" } });
  assert.equal(result.isError, undefined);
  assert.equal((result.structuredContent as { status: string }).status, "delivered");
  assert.ok(!("customerEmail" in (result.structuredContent as object)));
});

test("unknown order is a tool error the model can read", async () => {
  const result = await client.callTool({ name: "get_order", arguments: { orderId: "A-99999" } });
  assert.equal(result.isError, true);
  assert.match(JSON.stringify(result.content), /No order A-99999/);
});

test("malformed order ID is rejected before the handler runs", async () => {
  const result = await client.callTool({ name: "get_order", arguments: { orderId: "10234" } });
  assert.equal(result.isError, true);
  assert.match(JSON.stringify(result.content), /Input validation error/);
});
```

Run it:

```bash
node --test server.test.ts
```

```
✔ lists both tools (7.4ms)
✔ get_order returns structured data without the email (6.2ms)
✔ unknown order is a tool error the model can read (0.2ms)
✔ malformed order ID is rejected before the handler runs (0.3ms)
ℹ tests 4
ℹ pass 4
ℹ fail 0
```

`serveStdio` is named for its usual transport, but what it really does is serve a server factory over a stdio-style transport, which the in-memory pair is. Because `server.ts` only starts the real stdio server under `import.meta.main`, importing `createServer` in a test doesn't touch the process's stdin.

These tests don't involve a model at all, and they shouldn't: the server is ordinary code with ordinary inputs and outputs. Test it like any other service. Whether the *model* uses the tools well is a different question, answered by [evals](info:first-eval).
