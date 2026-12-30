# TypeScript for Java developers

This course uses TypeScript. If you already write JavaScript, TypeScript is JavaScript with type annotations, and you can skim this article. If you come from Java, most of what you know transfers, but a few ideas work differently, and those differences show up in every example: how types describe data, how unions replace enums and class hierarchies, and how `async`/`await` replaces `CompletableFuture`.

This isn't a full TypeScript course. It's the subset you need to read and write the code in this tutorial, explained in terms of Java. For more, the [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) is excellent.

## Running TypeScript

Node.js 24 and later can run `.ts` files directly:

```bash
node triage.ts
```

There's no compile step. Node **strips the type annotations** and runs the JavaScript that's left. That has two consequences:

1. **Types are not checked at runtime.** If the code has a type error, Node runs it anyway. To check types, run the TypeScript compiler (`npx tsc`) or rely on your editor, which runs it continuously. [Project setup](info:setup) sets this up.
2. **Only "erasable" syntax works.** Anything that has to generate JavaScript code, rather than just disappear, is rejected. The two you'd reach for from Java are `enum` and constructor parameter properties:

```ts
enum Status { Shipped, Delivered }   // ✗
```

```
SyntaxError [ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX]: TypeScript enum is not supported in strip-only mode
```

You won't miss them. The replacements below are more idiomatic anyway.

Coming from Java, think of it this way: the type checker is like `javac`'s checks, but the program runs without them. There's no equivalent of the JVM verifying types as the program runs, and no reflection over types: once stripped, they're gone.

## Types describe data, not classes

In Java, data usually lives in classes or records:

```java
record Order(String id, String customerName, double total, String status) {}

var order = new Order("A-10234", "Maya Chen", 189.0, "delivered");
```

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

There's no constructor, no `new`, no getters. This matters for AI work: model requests and responses are JSON, and JSON parses straight into plain objects. The SDK's types (`Anthropic.Message`, `Anthropic.MessageParam`) are types like this one, describing the JSON the API sends.

A few differences from Java types:

- **One number type.** `number` is a 64-bit float, like `double`. There's no `int`, `long` or `BigDecimal`. For money, that means you should be careful with sums; many systems store cents as integers.
- **`?` marks an optional field.** `deliveredAt?: string` means the field may be missing. Its type is `string | undefined`.
- **`null` and `undefined` both exist.** A missing field is `undefined`; JSON's `null` is `null`. TypeScript's strict mode forces you to handle both, which removes a whole class of `NullPointerException`.
- **`interface` vs `type`.** You'll see both: `interface Order { ... }` is nearly equivalent to `type Order = { ... }` for object shapes. This course uses `type`.

TypeScript also has classes, with fields, methods and `implements`, and they work much like Java's. You'll use them when you need state plus behavior (a client, a store), not for data.

## Structural typing

Java's type system is **nominal**: a class is a `HasId` only if it declares `implements HasId`. TypeScript's is **structural**: any value with the right shape fits.

```ts
type HasId = { id: string };

function logId(thing: HasId): void {
  console.log(thing.id);
}

logId(order);   // A-10234
```

`Order` never mentions `HasId`, but it has an `id: string`, so it qualifies. This is why you can pass a plain object literal to `client.messages.create(...)` without building a request class: if it has the right shape, it type-checks.

## Unions instead of enums and hierarchies

Where Java uses an `enum`, TypeScript uses a **union of string literals**:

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

Where Java uses a sealed interface with several record implementations, TypeScript uses a **discriminated union**: a union of object types that share a literal field, usually `type`. Checking that field **narrows** the type:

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

This is the single most important pattern in this course. A model response's `content` is an array of blocks of different types, exactly like `Block`, and you'll write `if (block.type === "text")` constantly. Java 21's pattern matching for `switch` over sealed types is the closest equivalent.

## Handling missing values

Two operators replace most null checks:

```ts
const date = order.deliveredAt?.slice(0, 10) ?? "not delivered";
```

- `a?.b` returns `undefined` instead of throwing if `a` is `null` or `undefined` (like `Optional.map`).
- `a ?? b` returns `b` if `a` is `null` or `undefined` (like `Optional.orElse`).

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
`const order = JSON.parse(text) as Order` compiles, but it checks nothing: if the JSON has no `id`, your code fails later, somewhere else. Types are erased at runtime, so data from a model, a user or an API must be validated with real code. This is the TypeScript version of trusting an unchecked cast.
```

## Generics

Generics look and work much like Java's (and, like all types here, they're erased at runtime):

```ts
function first<T>(items: T[]): T | undefined {
  return items[0];
}
```

You'll mostly *use* generic types (`Promise<Order>`, `Record<string, number>`, `Array<Anthropic.MessageParam>`) rather than write them.

## async/await instead of CompletableFuture

JavaScript runs your code on a single thread with an event loop. Anything that waits (an HTTP call, a timer, a file read) returns a **Promise**, the equivalent of `CompletableFuture`. `await` pauses the current function until the Promise settles, without blocking the thread:

```java
// Java
CompletableFuture<Order> one = orderService.fetch("A-10234");
CompletableFuture<Order> two = orderService.fetch("A-10871");
CompletableFuture.allOf(one, two).join();
double sum = one.join().total() + two.join().total();
```

```ts
// TypeScript
async function fetchOrder(id: string): Promise<Order> {
  // ... an HTTP call
}

const [one, two] = await Promise.all([fetchOrder("A-10234"), fetchOrder("A-10871")]);
const sum = one.total + two.total;
```

Two awaits in a row run **sequentially**; `Promise.all` runs them **concurrently**. With two calls that each take 100 ms, the first version takes about 200 ms and the second about 100 ms. With model calls that each take seconds, this difference matters a lot ([Latency](info:latency)).

Errors from an awaited Promise are thrown, so you handle them with ordinary `try`/`catch`. There are no checked exceptions, and the caught value has type `unknown`, so check it before using it:

```ts
try {
  const order = await fetchOrder("A-10234");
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
- Package imports use the package name, like Maven coordinates without the version.
- `import type { Order } from "./types.ts"` imports only a type; it disappears when types are stripped.
- There's no package-private visibility. If it's not exported, it's private to the file.

## npm for Maven users

| Maven / Gradle | npm |
|---|---|
| `pom.xml` / `build.gradle` | `package.json` |
| Maven Central | the npm registry |
| `mvn dependency:get`, adding a `<dependency>` | `npm install zod` |
| `<scope>test</scope>`, `testImplementation` | `npm install --save-dev typescript` |
| `~/.m2/repository` | `node_modules/` in each project |
| Lock file: none by default (Gradle: optional) | `package-lock.json`, always commit it |
| `mvn test` | `npm test`, or `node --test` |
| `mvn exec:java` | `node main.ts` |

`npm install` with no arguments installs everything listed in `package.json`, at the versions in `package-lock.json`. Run it after cloning a project.

## Things that will trip you up

- **No overloading.** One function name, one implementation. Use optional parameters or an options object instead.
- **Arrays are flexible.** `items.map(...)`, `items.filter(...)`, `items.find(...)` and friends replace most streams. They're eager and return new arrays.
- **`this` in callbacks.** Inside a regular `function`, `this` depends on how it's called. Arrow functions (`(x) => ...`) don't have that problem; use them for callbacks.
- **Object equality.** `===` on objects compares references, like `==` on Java objects. There's no `equals()` to override.
- **Integers are doubles.** `0.1 + 0.2` is `0.30000000000000004`, just as with Java doubles. Be deliberate with money.

## Summary

- Node 24+ runs `.ts` files by stripping types; use only erasable syntax (no `enum`, no parameter properties) and check types with `tsc` or your editor.
- Data is plain objects described by `type`s; typing is structural, so the right shape is enough.
- String-literal unions replace enums; discriminated unions plus narrowing on `.type` replace sealed hierarchies, and you'll use them on every model response.
- Types vanish at runtime: validate external data, including model output, with real checks or Zod.
- `async`/`await` with Promises replaces `CompletableFuture`; use `Promise.all` for concurrency and `try`/`catch` for errors.
- npm and `package.json` play the role of Maven and `pom.xml`; commit the lock file.
