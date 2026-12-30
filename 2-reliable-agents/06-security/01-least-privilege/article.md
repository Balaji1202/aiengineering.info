# Least privilege

An agent can do whatever its tools let it do. Not what the system prompt says it should do, not what it usually does: whatever the tools allow. The model can misread a request, follow an instruction hidden in a customer's email, or simply make a mistake, and when it does, the tools set the limit on the damage.

**Least privilege** is the old security rule that each part of a system gets only the access it needs for its job. For agents it is the most effective defense we have, because it doesn't depend on the model behaving well. This article applies it to Larkspur's returns agent.

## Ask "what's the worst this tool could do?"

Look at each tool and imagine the model calling it with the worst possible arguments. Here are two ways to give the returns agent access to orders:

| Tool | Worst case |
|---|---|
| `run_sql(query: string)` | Reads every customer's address, or runs `DELETE FROM orders`. |
| `get_order(orderId: string)` | Reads one order. |

The first tool is more flexible, and that's the problem: it can do anything the database user can do. The second can do one thing. As [Tool design](info:tool-design) said, a few narrow tools are easier for the model to use well; they're also much easier to secure.

The same goes for other "do anything" tools: `http_request(url, method, body)`, `run_shell(command)`, `send_email(to, subject, body)`. Each one turns a single mistake into an open door. Prefer tools that do one business action with typed arguments, such as `create_return_label(orderId)`, so your code can check, limit and log that action.

## Scope tools to the user

The model shouldn't decide who it's working for. That comes from your login system. Build the tools for each task from the authenticated session, so the identity is fixed in code and the model can't change it:

```ts
// Who the agent is working for. Comes from your login system, never from the model.
type Session = { customerEmail: string };

function makeTools(session: Session) {
  return {
    async get_order(input: { orderId: string }) {
      const order = orders.get(input.orderId);
      // Someone else's order looks exactly like a missing one.
      if (!order || order.customerEmail !== session.customerEmail) {
        return { error: `No order ${input.orderId} found for this customer.` };
      }
      const { id, status, items, total, deliveredAt } = order;
      return { id, status, items, total, deliveredAt };   // no email or address
    },

    async send_email(input: { subject: string; body: string }) {
      // No "to" parameter: the only possible recipient is the session's customer.
      console.log(`email to ${session.customerEmail}: ${input.subject}`);
      return { sent: true };
    },
  };
}

const tools = makeTools({ customerEmail: "maya.chen@example.com" });
console.log(await tools.get_order({ orderId: "A-10234" }));
console.log(await tools.get_order({ orderId: "A-10299" }));
```

With `orders` holding Maya's order A-10234 and another customer's order A-10299:

```
{
  id: 'A-10234',
  status: 'delivered',
  items: [ { sku: 'TBL-OAK-S', name: 'Oak side table', qty: 1, price: 89 } ],
  total: 89,
  deliveredAt: '2026-11-28'
}
{ error: 'No order A-10299 found for this customer.' }
```

Three decisions in this small piece of code do most of the work:

- **The ownership check is in the tool, not in the prompt.** Writing "only look up the customer's own orders" in the system prompt helps the model behave, but it's not a control. The `if` is.
- **The result has only the fields the task needs.** The customer's email and address stay out of the context, so they can't leak through it ([Data leakage](info:data-leakage)).
- **`send_email` has no recipient parameter.** An argument the model can't set is an argument an attacker can't set either.

```warn header="Don't confirm what exists"
Return the same "not found" for a missing order and for someone else's order. A different message ("this order belongs to another customer") tells an attacker which order IDs are real.
```

## Separate read from write

Reads and writes carry very different risks. A wrong read wastes a turn; a wrong write sends money or email. Keep them in separate tools and treat them differently:

- **Give each agent only the tools its job needs.** The triage agent from [Project 1](info:triage-plan) only classifies and drafts; it needs `get_order` and `search_policy`, and nothing that writes.
- **Check the list again when executing.** The model can produce a `tool_use` for a name it wasn't given. Your executor should refuse it, not look it up in a global registry.

```ts
const TOOL_SETS = {
  triage: ["get_order", "search_policy"],
  returns: ["get_order", "search_policy", "create_return_label", "issue_refund", "send_email"],
} as const;

type AgentKind = keyof typeof TOOL_SETS;

function toolsFor(kind: AgentKind): Anthropic.Tool[] {
  const allowed: readonly string[] = TOOL_SETS[kind];
  return allTools.filter((tool) => allowed.includes(tool.name));
}

// In the executor: check again. Never run a tool the agent wasn't given.
function assertAllowed(kind: AgentKind, toolName: string) {
  const allowed: readonly string[] = TOOL_SETS[kind];
  if (!allowed.includes(toolName)) {
    throw new Error(`Tool ${toolName} is not available to the ${kind} agent`);
  }
}
```

- **Put limits in the write tools.** `issue_refund` should refuse an amount above the order total, a second refund for the same order, and a refund for an order outside the return window. Those are business rules, so they live in code. Refunds over $100 also need a person's approval; [Approvals](info:approvals) builds that gate.

## Per-user credentials

Behind each tool is a call to some system: the order database, the payments API, the carrier. The question is: with whose credentials?

The easy answer is one service account with full access, shared by every agent and every customer. Then any mistake, by the model or by your code, can reach everything that account can.

Better options, from good to best:

1. **A service account per agent**, with permissions for that agent's tools only. The triage agent's database user can only `SELECT` from the orders table.
2. **Credentials scoped to the user**: the tool calls downstream APIs with a token for the signed-in customer or support agent, so the downstream system enforces its own access rules too.
3. **Short-lived tokens**: issued per task, expiring in minutes.

Whatever you choose, the model never sees the credentials. They live in your tool code and your secrets manager, not in the prompt, not in tool results. Anything in the context can come back out in a response.

## Allowlists

When a tool has to take an open-ended value, such as a URL, an email address or a file path, check it against a list you control instead of trying to spot bad values:

- A `fetch_tracking_page` tool accepts only `https` URLs on your carriers' hosts.
- A `send_email` tool, if it must take a recipient, accepts only addresses in the customer record.
- A file tool accepts only paths under one directory, after resolving `..`.

Better still, avoid the open-ended value. Instead of a URL, take a carrier name from an enum and a tracking number, and build the URL in code. [Prompt injection](info:prompt-injection) shows why this matters: an attacker who can plant text in the context will try to get the model to send data to a URL they control.

```smart header="MCP servers"
The same rules apply to tools that come from an MCP server: an MCP tool's annotations such as `readOnlyHint` are hints from the server, not guarantees. [MCP tool design](info:mcp-tool-design) covers scoping and authorization for MCP.
```

## Summary

- Tools set the limit on what an agent can do, whatever the prompt says. Design them for the worst case.
- Prefer narrow business-action tools over general ones like `run_sql`, `http_request` or `run_shell`.
- Build tools from the authenticated session; fix the identity and recipients in code, not in arguments.
- Separate read and write tools, give each agent only the tools it needs, and check the list again in the executor.
- Use credentials scoped per agent or per user, never shown to the model.
- Check open-ended values against allowlists, or remove them by taking IDs and enums instead.
