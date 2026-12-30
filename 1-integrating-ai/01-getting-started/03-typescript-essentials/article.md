# TypeScript essentials

This course uses TypeScript: JavaScript with type annotations. This article covers the part of it that every example relies on: how types describe data, how unions model "one of several kinds", how `async`/`await` handles waiting, and how files and packages fit together. If you already write TypeScript, skim the headings and move on.

This isn't a full TypeScript course. It's the subset you need to read and write the code in this tutorial. For more, the [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) is excellent.

## Running TypeScript

Node.js 24 and later can run `.ts` files directly:

```bash
node triage.ts
```

There's no compile step. Node **strips the type annotations** and runs the JavaScript that's left. That has two consequences:

1. **Types are not checked at runtime.** If the code has a type error, Node runs it anyway. To check types, run the TypeScript compiler (`npx tsc`) or rely on your editor, which runs it continuously. [Project setup](info:setup) sets this up.
2. **Only "erasable" syntax works.** Anything that has to generate JavaScript code, rather than just disappear, is rejected. The two features you're most likely to meet are `enum` and constructor parameter properties:

```ts
enum Status { Shipped, Delivered }   // ✗
```

```
SyntaxError [ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX]: TypeScript enum is not supported in strip-only mode
```

You won't miss them. The replacements below are more idiomatic anyway.

So there are two separate steps: the type checker reads your code and reports mistakes, and Node runs it without looking at the types at all. Once stripped, the types are gone: nothing checks them while the program runs.

## Types describe data

In TypeScript, data is usually a plain object, and a **type** describes its shape:

```ts
type Order = {
  id: string;
  customerName: string;
  total: number;
  status: "processing" | "shipped" | "delivered" | "returned";
  deliveredAt?: string;
};

const order: Order = {
  id: "A-10234",
  customerName: "Maya Chen",
  total: 189,
  status: "delivered",
  deliveredAt: "2026-11-04",
};
```

There's no class, no constructor and no `new`: `order` is an object literal, and the type only says which fields it must have. This matters for AI work: model requests and responses are JSON, and JSON parses straight into plain objects. The SDK's types (`Anthropic.Message`, `Anthropic.MessageParam`) are types like this one, describing the JSON the API sends.

A few details you'll see everywhere:

- **One number type.** `number` is a 64-bit floating-point number. There's no separate integer type. For money, be careful with sums; many systems store cents as integers.
- **`?` marks an optional field.** `deliveredAt?: string` means the field may be missing. Its type is `string | undefined`.
- **`null` and `undefined` both exist.** A missing field is `undefined`; JSON's `null` is `null`. TypeScript's strict mode makes you handle both before you use a value, which prevents a whole class of crashes.
- **`interface` vs `type`.** You'll see both: `interface Order { ... }` is nearly equivalent to `type Order = { ... }` for object shapes. This course uses `type`.

TypeScript also has classes, with fields, methods and `implements`. You'll use them when you need state plus behavior (a client, a store), not for data.

## Structural typing

A value fits a type if it has the right shape. Nothing has to declare that it implements anything:

```ts
type HasId = { id: string };

function logId(thing: HasId): void {
  console.log(thing.id);
}

logId(order);   // A-10234
```

`Order` never mentions `HasId`, but it has an `id: string`, so it qualifies. This is why you can pass a plain object literal to `client.messages.create(...)` without building a request class: if it has the right shape, it type-checks.

## Unions of string literals

When a value must be one of a fixed set, use a **union of string literals**:

```ts
type Category = "shipping" | "returns" | "billing" | "other";

let category: Category = "billing";   // ✓
category = "refunds";                  // ✗ compile error
```

The values are plain strings, so they serialize to JSON as-is and compare with `===`. When you also need the list at runtime (to validate a model's answer, for example), declare the array first and derive the type from it:

```ts
const CATEGORIES = ["shipping", "returns", "billing", "other"] as const;
type Category = (typeof CATEGORIES)[number];   // "shipping" | "returns" | "billing" | "other"
```

## Discriminated unions and narrowing

Often a value is one of several *kinds of object*, each with different fields. A **discriminated union** is a union of object types that share a literal field, usually `type`. Checking that field **narrows** the type:

```ts
type Block =
  | { type: "text"; text: string }
  | { type: "tool_use"; name: string; input: unknown };

function describe(block: Block): string {
  switch (block.type) {
    case "text":
      return `text: ${block.text}`;          // here, block is the text variant
    case "tool_use":
      return `tool call: ${block.name}`;     // here, the tool_use variant
  }
}
```

Inside `case "text"`, TypeScript knows `block` has a `text` field; reading `block.name` there is a compile error. This is the single most important pattern in this course. A model response's `content` is an array of blocks of different types, exactly like `Block`, and you'll write `if (block.type === "text")` constantly.

## Handling missing values

Two operators replace most null checks:

```ts
const date = order.deliveredAt?.slice(0, 10) ?? "not delivered";
```

- `a?.b` returns `undefined` instead of throwing if `a` is `null` or `undefined`.
- `a ?? b` returns `b` if `a` is `null` or `undefined`, and `a` otherwise.

Use `===` and `!==` for comparisons, never `==`, which does surprising type conversions.

## unknown, any and validating data

`unknown` means "some value, type not known yet". You can't use it until you check what it is, so it's the honest type for anything from outside your program: parsed JSON, a model's output, a tool's input.

```ts
const data: unknown = JSON.parse('{"total": 189}');

if (typeof data === "object" && data !== null && "total" in data && typeof data.total === "number") {
  console.log(data.total * 2);   // 378
}
```

Checks like that get tedious, so this course uses [Zod](https://zod.dev) to validate data against a schema ([Schemas](info:schemas)). `any` turns type checking off entirely; avoid it.

```warn header="A type annotation is not validation"
`const order = JSON.parse(text) as Order` compiles, but it checks nothing: if the JSON has no `id`, your code fails later, somewhere else. Types are erased at runtime, so data from a model, a user or an API must be validated with real code.
```

## Generics

A generic function or type takes a type as a parameter, written in angle brackets:

```ts
function first<T>(items: T[]): T | undefined {
  return items[0];
}

const firstOrder = first([order]);   // type: Order | undefined
```

You'll mostly *use* generic types (`Promise<Order>`, `Record<string, number>`, `Array<Anthropic.MessageParam>`) rather than write them. Like all types, they're erased at runtime.

## async and await

JavaScript runs your code on a single thread with an event loop. Anything that waits (an HTTP call, a timer, a file read) returns a **Promise**: an object that will later hold a result or an error. `await` pauses the current function until the Promise settles, without blocking the thread, so other work can run meanwhile:

```ts
async function fetchOrder(id: string): Promise<Order> {
  const response = await fetch(`https://orders.example.com/orders/${id}`);
  return (await response.json()) as Order;   // validate this in real code
}

const one = await fetchOrder("A-10234");
const two = await fetchOrder("A-10871");
```

An `async` function always returns a Promise. Two awaits in a row run **sequentially**: the second lookup starts only when the first has finished. To run them **concurrently**, start both and wait for both with `Promise.all`:

```ts
const [one, two] = await Promise.all([fetchOrder("A-10234"), fetchOrder("A-10871")]);
const sum = one.total + two.total;
```

With two calls that each take 100 ms, the first version takes about 200 ms and the second about 100 ms. With model calls that each take seconds, this difference matters a lot ([Latency](info:latency)).

Errors from an awaited Promise are thrown, so you handle them with ordinary `try`/`catch`. The caught value has type `unknown`, because anything can be thrown, so check it before using it:

```ts
try {
  const order = await fetchOrder("A-10234");
  console.log(order.total);
} catch (error) {
  if (error instanceof Error) {
    console.log(`Failed: ${error.message}`);
  }
}
```

In ES modules you can use `await` at the top level of a file, outside any function. Most examples in this course do.

```warn header="A forgotten await is a silent bug"
`const order = fetchOrder("A-10234")` without `await` gives you a Promise, not an order. TypeScript usually catches it when you then use `order.total`, but code that only *starts* an action (saving, sending an email) and never awaits it may fail without anyone noticing. Await every Promise, or handle it explicitly.
```

## Modules and imports

Each file is a module. Exports are explicit, and imports name what they use:

```ts
// policy.ts
export const RETURN_WINDOW_DAYS = 30;
export function isFinalSale(sku: string): boolean { /* ... */ }

// triage.ts
import { RETURN_WINDOW_DAYS, isFinalSale } from "./policy.ts";
import Anthropic from "@anthropic-ai/sdk";
```

- Local imports start with `./` and, when you run with Node directly, include the `.ts` extension.
- Package imports use the package name, as installed by npm.
- `import type { Order } from "./types.ts"` imports only a type; it disappears when types are stripped.
- Anything a file doesn't export is private to that file.

## Packages with npm

npm is Node's package manager. A project's `package.json` lists its name, its scripts and the packages it depends on, and `npm install` downloads them into the project's `node_modules/` folder:

```bash
npm install zod                       # a dependency the program needs to run
npm install --save-dev typescript     # a tool used only during development
```

Each install records the package in `package.json` and the exact version installed in `package-lock.json`. Commit both: the lock file makes every machine install the same versions. `npm install` with no arguments installs everything `package.json` lists, at the versions in the lock file; run it after cloning a project.

The `scripts` section names commands you run with `npm run <name>`, or just `npm test` for the `test` script. Tests in this course use Node's built-in runner, `node --test`.

## Things that will trip you up

- **No overloading.** One function name, one implementation. Use optional parameters or an options object instead.
- **Arrays have the loop helpers.** `items.map(...)`, `items.filter(...)`, `items.find(...)` and `items.reduce(...)` replace most hand-written loops. They're eager and return new arrays.
- **`this` in callbacks.** Inside a regular `function`, `this` depends on how it's called. Arrow functions (`(x) => ...`) don't have that problem; use them for callbacks.
- **Object equality.** `===` on objects compares references: two objects with the same fields are not `===`. Compare the fields you care about.
- **Floating-point sums.** `0.1 + 0.2` is `0.30000000000000004`. Be deliberate with money.

## Summary

- Node 24+ runs `.ts` files by stripping types; use only erasable syntax (no `enum`, no parameter properties) and check types with `tsc` or your editor.
- Data is plain objects described by `type`s; typing is structural, so the right shape is enough.
- String-literal unions model fixed sets of values; discriminated unions plus narrowing on `.type` model "one of several kinds", and you'll use them on every model response.
- Types vanish at runtime: validate external data, including model output, with real checks or Zod.
- `async`/`await` handles waiting; use `Promise.all` for concurrency and `try`/`catch` for errors.
- `package.json` lists dependencies and scripts; commit `package-lock.json` too.
