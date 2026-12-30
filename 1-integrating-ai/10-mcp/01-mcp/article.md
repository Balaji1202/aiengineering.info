# What MCP is

In [Tool calling](info:tools) you defined tools inside your own program: a JSON Schema for the model, a function for your code. That works well until a second application needs the same tools.

Larkspur Home has three AI features in the works: the support-ticket triage pipeline, an internal chat assistant for the support team, and a returns agent. All three need to look up orders. Without a standard, each team writes its own `get_order` definition, its own wrapper around the orders database, and its own error handling. When the orders schema changes, three copies break.

The **Model Context Protocol (MCP)** solves this. It's an open protocol for exposing tools and data to AI applications. The orders team writes one **MCP server** that offers `get_order`. Any application that speaks MCP can connect to it, list its tools and call them, whether that application is your own code, Claude Code, Claude Desktop, or an IDE.

A useful comparison for Java developers is JDBC: one standard interface, many databases behind it, and applications that don't need to know which one they're talking to. MCP does the same for "things an AI application can use".

## Hosts, clients and servers

MCP has three roles:

- The **host** is the AI application the user works with: your triage service, a chat app, an IDE. It owns the conversation with the model.
- A **client** lives inside the host and holds a connection to one server. A host connected to three servers has three clients.
- A **server** is a program that offers capabilities: the Larkspur orders server, a GitHub server, a filesystem server.

```
            host: support assistant
  ┌──────────────────────────────────────┐
  │   model  <──>  your code             │
  │                  ├── client ─────────┼──>  orders server
  │                  └── client ─────────┼──>  policy-docs server
  └──────────────────────────────────────┘
```

The model never talks to a server directly. The model asks for a tool call, exactly as in [the tool loop](info:tool-loop); your host code sees the `tool_use` block, forwards it to the right server through a client, and sends the result back to the model. MCP standardizes the part between your code and the tool, not the part between your code and the model.

## What a server offers

A server can offer three kinds of things. They differ in **who decides to use them**:

| Feature | What it is | Who decides to use it | Larkspur example |
|---|---|---|---|
| **Tools** | Functions with a JSON Schema input | The model | `get_order`, `find_orders_by_email` |
| **Resources** | Read-only data addressed by a URI | The application | `larkspur://policies/returns` |
| **Prompts** | Reusable prompt templates with arguments | The user | "Draft a reply to ticket {id}" |

Tools are by far the most used feature, and most of this section is about them. Resources suit data the application wants to load into context itself, such as a policy document it attaches to every conversation. Prompts show up in chat apps as commands the user picks from a menu.

In the other direction, a client can offer **elicitation**: a way for a server to ask the user a question through the host, for example to confirm an action or collect a missing value.

## Under the hood: JSON-RPC

MCP messages are [JSON-RPC 2.0](https://www.jsonrpc.org/specification): a request has a `method`, `params` and an `id`, and the response carries the same `id` with either a `result` or an `error`.

Here is the real traffic when a client lists the orders server's tools (we build that server in the [next article](info:mcp-server)). Lines starting with `>>` go from client to server, `<<` come back. They are trimmed for space:

```
>> {"jsonrpc":"2.0","id":0,"method":"tools/list","params":{"_meta":{
     "io.modelcontextprotocol/protocolVersion":"2026-07-28",
     "io.modelcontextprotocol/clientInfo":{"name":"larkspur-support","version":"1.0.0"},
     "io.modelcontextprotocol/clientCapabilities":{}}}}
<< {"jsonrpc":"2.0","id":0,"result":{"tools":[{"name":"get_order","title":"Get order",
     "description":"Look up one Larkspur Home order by its ID (format A-12345). ...",
     "inputSchema":{"type":"object","properties":{"orderId":{"type":"string",
       "pattern":"^A-\\d{5}$","description":"Order ID, e.g. A-10234"}},"required":["orderId"]},
     "annotations":{"readOnlyHint":true}, ...}]}}
```

And a tool call:

```
>> {"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_order",
     "arguments":{"orderId":"A-10871"},"_meta":{...}}}
<< {"jsonrpc":"2.0","id":1,"result":{
     "content":[{"type":"text","text":"{\"id\":\"A-10871\",\"customerName\":\"Sam Ortiz\",...}"}],
     "structuredContent":{"id":"A-10871","customerName":"Sam Ortiz","status":"shipped",...}}}
```

You'll rarely write these by hand; the SDKs do it. But when an integration misbehaves, reading the raw messages is the fastest way to see what went wrong.

## Stateless requests (spec 2026-07-28)

MCP is versioned by date. This tutorial uses the **2026-07-28** revision of the specification. Look at the `_meta` object in the requests above: every request carries the protocol version, the client's name and the client's capabilities. That's the core idea of this revision: **each request stands on its own**.

- There is no `initialize` handshake and no session. Earlier revisions opened every connection with an `initialize` request and, over HTTP, kept a session ID; both are gone.
- To learn what a server supports, a client may send `server/discover`. Servers must implement it:

```
>> {"jsonrpc":"2.0","id":"server-discover-probe-1","method":"server/discover","params":{"_meta":{...}}}
<< {"jsonrpc":"2.0","id":"server-discover-probe-1","result":{"supportedVersions":["2026-07-28"],
     "capabilities":{"tools":{"listChanged":true}},"ttlMs":0,"cacheScope":"private",
     "_meta":{"io.modelcontextprotocol/serverInfo":{"name":"larkspur-orders","version":"1.0.0"}}}}
```

`supportedVersions` lets the client pick a version both sides speak, and `capabilities` says what the server offers (here, tools). `ttlMs` and `cacheScope` tell the client how long, and for whom, it may cache the answer.

Statelessness matters for engineering, not just for the spec. A stateless server can run behind an ordinary load balancer as many identical instances, restart at any time, and scale like any REST service you've built.

```warn header="Older articles and SDKs"
Much of what you'll find online describes the 2025 revisions: the `initialize` handshake, `Mcp-Session-Id` headers, sampling and roots. If an example opens with `initialize`, it targets an older revision. The official TypeScript SDK v2 packages, `@modelcontextprotocol/server` and `@modelcontextprotocol/client`, implement 2026-07-28 and can still talk to older peers. The v1 package `@modelcontextprotocol/sdk` only speaks the older revisions.
```

## Transports

MCP messages travel over one of two standard **transports**.

**stdio.** The host starts the server as a child process and exchanges newline-delimited JSON-RPC over its standard input and output. This is the usual choice for local tools: the server runs on the user's machine with the user's permissions, and there's no network port to secure.

```warn header="stdout belongs to the protocol"
In a stdio server, the client reads every line on stdout as a protocol message, and the specification forbids writing anything else there. A stray `console.log("server started")` may be skipped by a lenient client, fail a request in a stricter one, or be misread if it happens to look like JSON. Log to stderr with `console.error`, or to a file.
```

**Streamable HTTP.** The server is a web service with a single endpoint, for example `https://mcp.larkspur.example/mcp`. Each request is an HTTP `POST`; the server answers with plain JSON, or with a short Server-Sent Events stream when it needs to send progress before the result. This is the choice for shared, remote servers: one orders server for every team, with authentication in front of it ([MCP tool design and security](info:mcp-tool-design) covers OAuth).

When you run an HTTP server locally, bind it to `127.0.0.1`, not `0.0.0.0`, and validate the `Origin` header, so a web page open in the user's browser can't call it.

## Beyond the core

The specification keeps the core small and adds features as **extensions** that clients and servers opt into. Examples:

- **Tasks** (`io.modelcontextprotocol/tasks`): for long-running tool calls. The server returns a task handle at once, and the client polls it with `tasks/get` instead of holding a request open for minutes.
- **MCP Apps**: servers that ship interactive UI for hosts to display.
- **Skills over MCP**: servers that distribute packaged instructions for agents.

Some older features are **deprecated** in 2026-07-28: **sampling** (a server asking the client's model to generate text), **roots** (a client telling a server which folders it may use), and protocol **logging** (stdio servers should log to stderr; HTTP servers use normal observability, see [Tracing](info:tracing)). Deprecated features still work during a transition period, but don't build new things on them.

## When to use MCP

MCP is an integration standard, not a requirement. Use it when:

- Several applications, or third-party hosts like Claude Code and IDEs, should share the same tools.
- A separate team owns the system the tools wrap, and should own the tools too.
- You want to use existing servers others have built: databases, issue trackers, cloud services.

If one application uses a tool and nobody else ever will, a plain function in your code, as in [Tool calling](info:tools), is simpler. You can still move it into an MCP server later; the tool definition barely changes.

```smart header="Other providers"
MCP isn't tied to Claude. OpenAI, Google, and many open-source frameworks support MCP servers, so a server you write once works with hosts built on any of them. What differs is the host side: how each SDK turns MCP tools into its own tool format.
```

## Summary

- MCP is an open protocol that lets any AI application use tools and data from any MCP server: write the integration once, use it everywhere.
- Hosts own the conversation with the model; each client connects to one server; servers offer tools (model-controlled), resources (application-controlled) and prompts (user-controlled).
- Messages are JSON-RPC 2.0. In spec 2026-07-28 every request carries its protocol version and client capabilities in `_meta`, there's no handshake or session, and `server/discover` tells a client what a server supports.
- stdio is for local servers (never write non-protocol output to stdout); Streamable HTTP is for shared remote servers (one endpoint, POST, JSON or SSE responses).
- Sampling, roots and protocol logging are deprecated; long-running work uses the Tasks extension.
- Use MCP when tools are shared across applications or teams; a plain in-process tool is fine otherwise.
