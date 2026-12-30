# aiengineering.info

A free, open-source tutorial for developers who want to become **applied AI systems engineers**: people who build, evaluate, secure and run LLM-powered features and agents in production.

It assumes you can program in some language and know what an HTTP request and JSON are. All examples are in **TypeScript**, and a short [TypeScript essentials](1-integrating-ai/01-getting-started/03-typescript-essentials/article.md) article covers the part of the language the course uses.

It's organized like a textbook, in three parts:

1. **Integrating AI into applications**: how LLMs work, calling the API, structured outputs, tool calling, context engineering, embeddings and RAG, the Model Context Protocol, agent basics and a first eval. Ends with a project that automates a support workflow end to end.
2. **Building reliable agents**: evals in depth, observability, state, durable execution, failure recovery, security, human-in-the-loop, cost and latency, and when not to use an agent. Ends with a production-ready agent.
3. **Additional articles**: deployment, testing, governance, and reference material.

Every article is short, builds on the previous ones, and has runnable examples. Many end with tasks that have solutions.

The structure is modeled on [javascript.info](https://javascript.info) ([source](https://github.com/javascript-tutorial/en.javascript.info)) and its sibling [java.info](https://github.com/Balaji1202/java.info).

## What you need

- Node.js 24 or later (it runs `.ts` files directly).
- A Claude API account. Examples use the official [`@anthropic-ai/sdk`](https://www.npmjs.com/package/@anthropic-ai/sdk); notes explain how other providers differ.
- Running the examples costs a little money. [Project setup](1-integrating-ai/01-getting-started/02-setup/article.md) shows how to set a spending limit first.

## Repository layout

```
1-integrating-ai/               Part 1
  index.md                      part title and introduction
  03-calling-the-api/           a section
    index.md                    section title
    01-first-request/           an article; its slug is "first-request"
      article.md                the article
      1-ask-about-an-order/     a task
        task.md
        solution.md
2-reliable-agents/              Part 2
3-deployment/ … 6-reference/    Part 3: one folder per topic, holding its articles directly
tools/                          site builder
```

The numbers in folder names set the order. The part after the number is the article's **slug**, used in links: `[Streaming](info:streaming)`.

## Previewing locally

You need Python 3.10+.

```bash
pip install -r tools/requirements.txt
python3 tools/build.py
python3 -m http.server -d build
```

Then open http://localhost:8000. The build fails if two articles share a slug or an `info:` link points to an article that doesn't exist.

## Publishing

The site is built and deployed to GitHub Pages by `.github/workflows/deploy.yml` on every push to `main`. Pull requests run the same build as a check.

## Contributing

Fixes and new articles are very welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first: it explains the file format and the writing style.

## License

See [LICENSE.md](LICENSE.md).
