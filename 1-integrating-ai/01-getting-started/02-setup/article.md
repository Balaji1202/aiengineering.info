# Project setup

In this article we set up everything the rest of the course needs: Node.js, a TypeScript project, the Claude SDK, and credentials, finishing with a short script that proves it all works. It takes about fifteen minutes, and you only do it once.

## Install Node.js 24 or later

The examples run TypeScript files directly with Node, which needs Node.js 24 or later. Check what you have:

```bash
node --version
```

```
v24.11.0
```

Any version from 24 up is fine. If yours is older, or `node` isn't found, install the current LTS release from [nodejs.org](https://nodejs.org), or with a version manager such as `nvm` or `fnm` if you work on several projects with different Node versions.

## Create the project

Make a folder for your work and turn it into an npm project:

```bash
mkdir larkspur-ai
cd larkspur-ai
npm init -y
npm pkg set type=module
```

`npm init -y` creates `package.json`, the npm equivalent of `pom.xml` ([TypeScript for Java developers](info:typescript-for-java-devs#npm-for-maven-users) has a translation table). `npm pkg set type=module` tells Node to treat files as ES modules, which lets you use `import` and top-level `await`. Without it, the examples fail with a warning about loading an ES module.

Now install the Claude SDK and, as development tools, the TypeScript compiler and Node's type definitions:

```bash
npm install @anthropic-ai/sdk
npm install --save-dev typescript @types/node
```

Node runs `.ts` files without the compiler; you install TypeScript to **check** types. Create `tsconfig.json` in the project folder:

```json
{
  "compilerOptions": {
    "target": "esnext",
    "module": "nodenext",
    "strict": true,
    "noEmit": true,
    "allowImportingTsExtensions": true,
    "erasableSyntaxOnly": true,
    "verbatimModuleSyntax": true,
    "types": ["node"]
  }
}
```

The important settings: `strict` turns on the checks that catch real bugs, `noEmit` says "check only, don't generate JavaScript", and `erasableSyntaxOnly` rejects syntax that Node can't strip, like `enum`. Check the whole project at any time with:

```bash
npx tsc
```

No output means no errors. Your editor uses the same file: VS Code, WebStorm and IntelliJ IDEA all show TypeScript errors as you type.

Finally, create `.gitignore` before you create anything secret:

```
node_modules/
.env
```

## Get access to the API

Calls to Claude go to the Claude API, which is billed separately from any Claude chat subscription. You need an account in the **Claude Console** at [platform.claude.com](https://platform.claude.com), with some credit added under Billing. The examples in this course are small; running them costs little, but it isn't free.

There are two ways to give your code credentials. Use the first one on your own machine if you can.

### Option 1: sign in with the ant CLI

`ant` is Anthropic's command-line tool. Install it (pick one):

```bash
# macOS with Homebrew
brew install anthropics/tap/ant

# Linux, WSL, or macOS without Homebrew
curl -fsSL https://platform.claude.com/install/ant.sh | sh
```

Then sign in:

```bash
ant auth login
```

A browser tab opens. Sign in to the Console (or create an account), pick the organization and workspace to use, and approve. `ant` stores a short-lived token in your user configuration folder, outside the project. The SDK finds it automatically, so `new Anthropic()` just works, with no key in your code or your shell.

Check which credentials are active at any time:

```bash
ant auth status
```

```warn header="Java developers: two programs called ant"
If you have Apache Ant installed, typing `ant` may run the Java build tool instead, and you'll see `Buildfile: build.xml does not exist!`. Run `which -a ant` to see both, and call Anthropic's by its full path (the install script prints it), for example `~/.local/bin/ant auth login`.
```

The [CLI quickstart](https://platform.claude.com/docs/en/cli-sdks-libraries/cli/quickstart) has other install options and details.

### Option 2: an API key in the environment

If you can't use the CLI, or you're setting up a server or CI job, use an **API key**. Create one in the Console under API keys. You'll see it only once.

The SDK reads it from the `ANTHROPIC_API_KEY` environment variable. Put it in a `.env` file in the project folder:

```
ANTHROPIC_API_KEY=sk-ant-...
```

and tell Node to load that file when it runs a script:

```bash
node --env-file=.env hello.ts
```

Or export it in your shell profile instead, and run scripts with plain `node hello.ts`.

```warn header="Keys never go in code"
Never write an API key into a source file, a test, a config file you commit, or a chat message. Keys in git history are found by scanners within minutes, and anyone who has one can spend your money. Keep `.env` in `.gitignore`. If a key leaks, delete it in the Console right away and create a new one.
```

If `ANTHROPIC_API_KEY` is set, it takes priority over an `ant auth login` sign-in. That's a common source of confusion when an old, revoked key is still exported in your shell: `ant auth status` shows which one won.

## Set a spend limit

Before you write a loop that calls a model, put a ceiling on what a bug can cost. In the Console, under your organization's limits, you can set a monthly spend limit for the organization and for each workspace. When the limit is reached, requests fail with an error until the next month or until you raise the limit. That's exactly what you want if a script runs away overnight.

A sensible setup while learning: a dedicated workspace for this course, with a low monthly limit.

## Smoke test

First, check that your credentials are accepted. Listing models doesn't generate any text:

```bash
ant models list
```

Then check the whole chain from your own code. Create `hello.ts`:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1000,
  messages: [{ role: "user", content: "Say hello to a new AI engineer in one short sentence." }],
});

for (const block of response.content) {
  if (block.type === "text") {
    console.log(block.text);
  }
}
console.log(response.usage);
```

Run it (add `--env-file=.env` if you use a key file):

```bash
node hello.ts
```

A typical result:

```
Welcome aboard. Your first model call worked, and that's the hardest part of setup done!
{ input_tokens: 21, output_tokens: 23, ... }
```

Don't worry about the details of the request yet; [Your first request](info:first-request) goes through every field.

## When it doesn't work

| What you see | Likely cause | Fix |
|---|---|---|
| `Could not resolve authentication method` | The SDK found no credentials. | Run `ant auth login`, or set `ANTHROPIC_API_KEY` (and pass `--env-file=.env` if it's in a file). |
| `401` / `authentication_error` | Credentials found but rejected: an old or revoked key, or an expired sign-in. | `ant auth status` to see which credential won. Unset a stale `ANTHROPIC_API_KEY`, or run `ant auth login` again. |
| "Your credit balance is too low" | The organization has no credit. | Add credit in the Console under Billing. Signing in again won't help. |
| An error about a spend limit being reached | The monthly limit you set has been hit. | Raise the limit in the Console, or wait for the next month. |
| `Warning: Failed to load the ES module ... set "type": "module"` | `package.json` has no `"type": "module"`. | `npm pkg set type=module` |
| `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX` | You used `enum` or another non-erasable feature. | See [TypeScript for Java developers](info:typescript-for-java-devs). |
| `ERR_UNKNOWN_FILE_EXTENSION ".ts"` | Node is too old to run TypeScript. | Install Node 24 or later. |
| `ReferenceError: __dirname is not defined` | ES modules don't have `__dirname`. | Use `import.meta.dirname`. |

## Summary

- Use Node.js 24 or later, and an npm project with `"type": "module"`.
- Install `@anthropic-ai/sdk`, plus `typescript` and `@types/node` as dev dependencies; check types with `npx tsc`.
- Sign in with `ant auth login` on your own machine; use an `ANTHROPIC_API_KEY` environment variable where you can't. Never put a key in code.
- Set a monthly spend limit in the Console before you start.
- Confirm everything with `ant models list` and a one-request smoke test.
