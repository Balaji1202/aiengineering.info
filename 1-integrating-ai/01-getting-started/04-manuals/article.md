# Manuals and specifications

This course teaches you the ideas and the patterns. It can't be your reference for every field, limit and price, because in AI engineering those change every few months. A model you use today will be retired; a parameter that's optional now may be rejected next year. Part of the job is knowing where the authoritative answer lives, and checking it instead of trusting memory, blog posts, or a model's own (outdated) knowledge.

This article is a short map of those sources, and a habit for keeping up without drowning in announcements.

## The provider's documentation

For the Claude API, everything starts at [platform.claude.com/docs](https://platform.claude.com/docs). The parts you'll use most:

- **Guides** for each feature: messages, streaming, tool use, structured outputs, prompt caching, batch processing. They explain how a feature behaves, its limits, and the edge cases.
- **API reference.** Every endpoint, request field and response field, with types. When you're unsure whether a field exists or what it's called, look here, or in the SDK's TypeScript types, which are generated from the same specification.
- **Models overview.** Current model IDs, context windows, output limits, and training cutoffs. Also the deprecation and retirement dates of older models.
- **Pricing.** Per-token prices for each model, plus the discounts for caching and batches.
- **Release notes.** Dated entries for new models, features and changed defaults.
- **Errors and rate limits.** What each HTTP status means and what your limits are.

```smart header="Docs in Markdown"
Pages on the Claude docs site are also available as Markdown: add `.md` to the page's URL. That's handy when you want to read a page in a terminal, diff it against last month's version, or give it to a model as context, for example to help you migrate code to a new API version.
```

## The SDK

The TypeScript SDK lives at [github.com/anthropics/anthropic-sdk-typescript](https://github.com/anthropics/anthropic-sdk-typescript). Three things in it are worth knowing:

- **The README** shows client options (timeouts, retries, custom `fetch`), streaming, pagination and error handling.
- **The CHANGELOG** lists what changed in each version. Read it before you upgrade.
- **The type definitions** in `node_modules/@anthropic-ai/sdk`. Your editor's "go to definition" on `client.messages.create` takes you to the exact request type, with comments. This is often the fastest way to answer "what's this field called?"

## Live facts from the API

Some facts are better read from the API than from any page. The Models API returns what each model supports, for your account, right now:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const model = await client.models.retrieve("claude-opus-5-6");
console.log(model.display_name);       // Claude Opus 5.6
console.log(model.max_input_tokens);   // the context window, e.g. 1000000
console.log(model.max_tokens);         // the largest max_tokens you can request
```

If your code needs to know a limit, for example to decide whether a document fits, read it from here rather than copying a number into a constant that goes stale. [Choosing a model](info:choosing-a-model) uses this to compare models.

## Other providers

You'll read other providers' documentation even if you build on Claude: for embeddings ([Embeddings](info:embeddings) uses Voyage AI), to compare models, or because a library you use supports several providers. OpenAI and Google Gemini both publish an API reference, model pages with limits and prices, and a changelog, organized much like Anthropic's.

Most provider documentation shows Python first. [Reading Python examples](info:reading-python-examples) shows how to translate them to TypeScript.

## Specifications and standards

Some of what you'll use isn't owned by one provider:

- **Model Context Protocol (MCP).** The specification at [modelcontextprotocol.io](https://modelcontextprotocol.io) defines how AI applications connect to tools and data. It's versioned by date, and versions differ in important ways. When an MCP tutorial disagrees with another, check which specification version each one targets. The [MCP](info:mcp) chapter uses the 2026-07-28 version.
- **JSON Schema** at [json-schema.org](https://json-schema.org) describes tool inputs and structured outputs.
- **OpenTelemetry** at [opentelemetry.io](https://opentelemetry.io) defines the tracing used in [Tracing](info:tracing), including semantic conventions for generative AI.
- **OAuth 2.1** and related RFCs, if you build MCP servers that need authorization.

And the everyday tools: the [Node.js API docs](https://nodejs.org/docs/latest/api/) (`node:test`, `node:sqlite`, `fetch`), the [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html), and [Zod](https://zod.dev).

## Keeping up without chasing hype

New models, frameworks and techniques are announced every week, and most announcements claim a breakthrough. You can't follow all of it, and you don't need to. A few habits keep you current where it matters:

**Follow the changes that affect your code.** Subscribe to the release notes of the APIs and SDKs you actually call. When a model you use gets a deprecation date, put the migration on your calendar.

**Pin versions and upgrade on purpose.** Your `package-lock.json` pins the SDK version; model IDs in your config pin the model. Upgrade one at a time, read the changelog, and run your tests and [evals](info:first-eval) before shipping.

**Let your evals judge new models.** When a new model is announced, don't debate the benchmark charts: run your eval set against it. If it scores better on your task at an acceptable price, switch. If not, ignore the launch. This is the single best defense against hype, and it's why evals appear so early in this course.

**Prefer primary sources.** For "does the API support X?", the documentation and the SDK types beat a blog post, a forum answer, or a model's answer. Models in particular are trained on older documentation and confidently describe parameters that no longer exist. When an AI coding assistant writes API code for you, check the field names against the reference.

**Learn the stable ideas deeply.** Tokens, context, tool calling, retrieval, evals, idempotency, least privilege: these ideas have stayed stable while models and SDKs changed many times. Frameworks come and go; the ideas underneath transfer.

```warn header="Watch for outdated code"
Code you find online, and code a model writes for you, often uses fields that current models reject: `temperature` on current Claude models, a "thinking budget" where only effort is accepted, or model IDs that were retired. If an example fails with a 400 error, check it against the current docs before debugging anything else.
```

## Summary

- The provider's docs are the source of truth: guides, API reference, models overview, pricing and release notes. On the Claude docs, add `.md` to a page's URL to get Markdown.
- The SDK's README, CHANGELOG and type definitions answer most "what's it called?" questions.
- Read live limits from the Models API instead of hard-coding them.
- Standards such as MCP, JSON Schema and OpenTelemetry have their own versioned specs; check which version a tutorial targets.
- Keep up by following release notes for what you use, upgrading deliberately, and letting your own evals decide whether a new model is worth it.
