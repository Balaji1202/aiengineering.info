deep: true

---

# Reading Python examples

This deep dive builds on [Your first request](info:first-request). You can skip it: every example in this course is in TypeScript. Read it when you find documentation, a cookbook or a notebook that only shows Python.

Most AI documentation, cookbooks, papers and blog posts show Python first. The Anthropic docs have TypeScript tabs for most pages, but sooner or later you'll find a notebook or a library README with Python only. You don't need to learn Python to use them. The SDKs for both languages are built from the same API definition, so the translation is mostly mechanical.

This reference covers the Python you'll meet in AI examples and how each piece maps to the TypeScript used in this course.

## The same request, side by side

Python:

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=1000,
    system="You are a support assistant for Larkspur Home.",
    messages=[{"role": "user", "content": "Can I return a lamp after 3 weeks?"}],
)

print(response.content[0].text)
print(response.usage.input_tokens)
```

TypeScript:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1000,
  system: "You are a support assistant for Larkspur Home.",
  messages: [{ role: "user", content: "Can I return a lamp after 3 weeks?" }],
});

for (const block of response.content) {
  if (block.type === "text") console.log(block.text);
}
console.log(response.usage.input_tokens);
```

What changed:

- **Keyword arguments become one object.** `create(model="...", max_tokens=1000)` becomes `create({ model: "...", max_tokens: 1000 })`.
- **Field names stay the same.** Request and response fields are snake_case in both SDKs, because they're the API's JSON field names: `max_tokens`, `stop_reason`, `input_tokens`. Don't convert them to camelCase.
- **Python dicts are object literals.** `{"role": "user"}` becomes `{ role: "user" }`.
- **`await`.** The Python client above is synchronous: the call blocks until the response arrives. In TypeScript every API call returns a promise.
- **`content[0].text`.** Python examples often read the first block directly. TypeScript won't compile that, and on current models it's wrong anyway, because the first block is often `thinking`. Loop over the blocks and check `type`, as in [Your first request](info:first-request).

## A translation table

| Python | TypeScript |
|---|---|
| `import anthropic` / `from anthropic import Anthropic` | `import Anthropic from "@anthropic-ai/sdk";` |
| `client = anthropic.Anthropic()` | `const client = new Anthropic();` |
| `anthropic.AsyncAnthropic()` | Not needed: the TypeScript client is always async. |
| `None`, `True`, `False` | `null`, `true`, `false` |
| `f"Order {order_id}"` | `` `Order ${orderId}` `` |
| `"""multi-line"""` | `` `multi-line` `` (template literal) |
| `[t.upper() for t in tags if t]` | `tags.filter((t) => t).map((t) => t.toUpperCase())` |
| `len(items)` | `items.length` |
| `os.environ["ANTHROPIC_API_KEY"]` | `process.env.ANTHROPIC_API_KEY` |
| `json.loads(text)` / `json.dumps(obj)` | `JSON.parse(text)` / `JSON.stringify(obj)` |
| `with open("policy.md") as f: text = f.read()` | `const text = readFileSync("policy.md", "utf8");` |
| `asyncio.gather(*tasks)` | `await Promise.all(tasks)` |
| `try: ... except X as e:` | `try { ... } catch (err) { if (err instanceof X) ... }` |
| `def f(x: str) -> int:` | `function f(x: string): number` |
| `snake_case` variables | `camelCase` variables (but API fields stay snake_case) |

## Client options

Client options are the one place where names differ, because they're SDK settings, not API fields. Python uses snake_case; TypeScript uses camelCase.

```python
client = anthropic.Anthropic(timeout=20.0, max_retries=5)
```

```ts
const client = new Anthropic({ timeout: 20 * 1000, maxRetries: 5 });
```

```warn header="Python timeouts are seconds; TypeScript timeouts are milliseconds"
`timeout=20.0` in Python is 20 seconds. Copy `timeout: 20` into TypeScript and you get 20 milliseconds, and every request fails. Multiply by 1000.
```

## Streaming: `with` blocks

Python uses a `with` block for anything that must be closed when you're done, like a file or a stream:

```python
with client.messages.stream(
    model="claude-opus-5-6",
    max_tokens=2000,
    messages=[{"role": "user", "content": "Write a short apology for a late delivery."}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
    message = stream.get_final_message()
```

In TypeScript there's no `with`; the stream object cleans up after itself when it finishes:

```ts
const stream = client.messages.stream({
  model: "claude-opus-5-6",
  max_tokens: 2000,
  messages: [{ role: "user", content: "Write a short apology for a late delivery." }],
});

stream.on("text", (text) => process.stdout.write(text));
const message = await stream.finalMessage();
```

`stream.text_stream` maps to the `"text"` event, and `get_final_message()` to `finalMessage()`. See [Streaming](info:streaming).

## Async Python

Python has two clients: `Anthropic` (blocking) and `AsyncAnthropic` (for `async def` code). Async examples look like this:

```python
async def classify_all(emails):
    tasks = [async_client.messages.create(model="claude-opus-5-6", max_tokens=1000,
             messages=[{"role": "user", "content": f"Classify: {e}"}]) for e in emails]
    return await asyncio.gather(*tasks)
```

In TypeScript you don't need a second client. `async def` is `async function`, `await` is `await`, and `asyncio.gather` is `Promise.all`:

```ts
const responses = await Promise.all(
  emails.map((email) =>
    client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 1000,
      messages: [{ role: "user", content: `Classify into shipping, returns, billing or other: ${email}` }],
    }),
  ),
);
```

Python's blocking client waits for each call before the next line runs; `AsyncAnthropic` returns awaitables, like the Promises in TypeScript. TypeScript only has the second kind.

## Pydantic models become Zod schemas

Python examples describe data shapes with **Pydantic** classes. The TypeScript equivalent is a **Zod** schema, which the course uses for [structured outputs](info:schemas) and [tools](info:tools):

```python
from typing import Literal, Optional
from pydantic import BaseModel

class Ticket(BaseModel):
    category: Literal["shipping", "returns", "billing", "other"]
    order_id: Optional[str]

response = client.messages.parse(
    model="claude-opus-5-6",
    max_tokens=1000,
    messages=[{"role": "user", "content": "Classify: 'My order A-10234 never arrived.'"}],
    output_format=Ticket,
)
print(response.parsed_output.category)
```

```ts
import Anthropic from "@anthropic-ai/sdk";
import { zodOutputFormat } from "@anthropic-ai/sdk/helpers/zod";
import { z } from "zod";

const Ticket = z.object({
  category: z.enum(["shipping", "returns", "billing", "other"]),
  order_id: z.string().nullable(),
});

const client = new Anthropic();

const response = await client.messages.parse({
  model: "claude-opus-5-6",
  max_tokens: 1000,
  messages: [{ role: "user", content: "Classify: 'My order A-10234 never arrived.'" }],
  output_config: { format: zodOutputFormat(Ticket) },
});

console.log(response.parsed_output?.category);
```

`Literal[...]` maps to `z.enum([...])`, and `Optional[str]` (which allows `None`) to `.nullable()`. Python's helper takes the class as `output_format=`; the TypeScript helper goes in `output_config.format`.

## Tools: decorators become helper functions

Python examples often define tools with a **decorator**, `@beta_tool`, which turns a function, its type hints and its docstring into a tool definition:

```python
from anthropic import beta_tool

@beta_tool
def get_order(order_id: str) -> str:
    """Look up a Larkspur order by its ID, such as A-10234.

    Args:
        order_id: The order ID, such as A-10234.
    """
    return json.dumps({"id": order_id, "status": "shipped"})
```

TypeScript has no runtime type hints to read, so you describe the input with a schema instead:

```ts
import { betaZodTool } from "@anthropic-ai/sdk/helpers/beta/zod";
import { z } from "zod";

const getOrder = betaZodTool({
  name: "get_order",
  description: "Look up a Larkspur order by its ID, such as A-10234.",
  inputSchema: z.object({
    order_id: z.string().describe("The order ID, such as A-10234"),
  }),
  run: async ({ order_id }) => JSON.stringify({ id: order_id, status: "shipped" }),
});
```

Method names follow each language's style: Python's `client.beta.messages.tool_runner(...)` is `client.beta.messages.toolRunner(...)` in TypeScript. [The tool loop](info:tool-loop) explains what the runner does.

## Things that don't translate directly

- **Notebooks.** Many examples are Jupyter notebooks, where top-level `await` and displaying a value by writing it on the last line both work. In a `.ts` file, top-level `await` works too (in ES modules), but use `console.log` to print.
- **NumPy and pandas.** Embedding examples often use NumPy for vector math and pandas for tables. For small data, plain arrays and loops are fine; [Vector search](info:vector-search) computes cosine similarity in a few lines of TypeScript. For large data, use a database.
- **Python-only libraries.** Some tools exist only in Python. Before you translate a large example, check whether the idea needs the library at all, or whether there's an HTTP API you can call directly.
- **Old examples.** A lot of published code uses parameters that current models reject, such as `temperature` or `budget_tokens`, or prefilled assistant messages. The language isn't the only thing to translate; check the example against the current API too.

```smart header="Let the types help"
When you translate, write the TypeScript and let the compiler check it against the SDK. If a field name is wrong or a type doesn't fit, you'll know before the first request. That's one of the advantages of working in TypeScript.
```

## Summary

- The Python and TypeScript SDKs mirror each other: same methods, same snake_case API fields. Keyword arguments become one object; every call is awaited.
- Client options differ in style: `max_retries` becomes `maxRetries`. Python timeouts are seconds; TypeScript timeouts are milliseconds.
- `with ... as stream` and `text_stream` become `messages.stream()`, `.on("text")` and `finalMessage()`.
- `AsyncAnthropic` and `asyncio.gather` become the normal client and `Promise.all`.
- Pydantic models become Zod schemas; `@beta_tool` becomes `betaZodTool`.
- Don't copy `content[0].text`; loop over blocks. And check old examples against the current API, not just the current language.
