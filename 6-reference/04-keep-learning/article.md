# Keep learning

You've reached the end of the course. You can call a model and handle what comes back, get typed data out of it, give it tools, ground it in your own documents, measure it with an eval, and run an agent that survives crashes, asks a person before it moves money, and tells you what it costs. That's a real foundation. It's also a starting point: this field changes every few months, and most of what you'll learn next you'll learn from systems you build and run.

This page is about how to keep going on your own. None of it needs permission or a budget beyond a few dollars of API usage. It needs a habit.

## The loop

Most of what this course did can be described as one loop, and you can keep running it without the course:

1. **Read** how something works: a docs page, a release note, a paper, someone's write-up of a system.
2. **Build** a small version and run it on real data.
3. **Measure** it with an eval, and break it on purpose.
4. **Write down** what you learned and what you'd decide differently.

The third step is the one people skip, and it's the one that matters most in AI engineering. A demo that works on five inputs tells you almost nothing; twenty labeled cases and a score tell you something you can act on ([Your first eval](info:first-eval)). Make "how will I measure it?" the first question of every experiment.

## Follow the primary sources

Model behavior, API features and prices change faster than any tutorial, including this one. The habit that keeps you current is reading the primary sources, as [Manuals and specifications](info:manuals) showed:

- **Release notes and model announcements.** When a new model ships, read what changed: context window, pricing, new parameters, removed ones. Then run your eval on it before you switch. A new model is a change like any other.
- **Migration guides and deprecation pages.** Model IDs retire on a schedule. Keep them in configuration and check the deprecation page every few months, so a migration is planned, not an outage.
- **The API reference, not blog posts.** When a blog post and the reference disagree, the reference wins. Many posts online describe parameters that have since been renamed or removed.
- **Specifications you build on.** MCP is versioned by date; read the changelog of each new revision for what it breaks.

```smart header="Read with your eval open"
A claim like "the new model is better at extraction" is a hypothesis about *your* task. The fastest way to test it is the eval you already have: change the model name in one place, run it, and compare per field, not just overall.
```

## Read write-ups of real systems

Engineering blogs and incident reports from teams running LLM features in production are the most concentrated education available, because each one is a real system meeting a problem its designers didn't fully expect: a prompt injection that leaked data, a cost spike from a loop that never stopped, a quality drop after a model update, an eval that rewarded the wrong thing.

How to read one so that it teaches you something:

- **Guess the cause before you read it.** Read the symptoms, stop, and write down your hypothesis. Then compare.
- **Map it to the course.** Most problems are a handful of patterns in new clothes: missing [stopping conditions](info:stopping-conditions), a tool with more permission than its job needs ([least privilege](info:least-privilege)), untrusted text treated as instructions ([prompt injection](info:prompt-injection)), a cache invalidated by a timestamp ([prompt caching](info:prompt-caching)), a judge nobody checked ([graders](info:graders)). Name the pattern and link it to the article that teaches it.
- **Look at how it was detected.** Was it a trace, a cost alert, an eval in CI, or a customer complaint? The answer tells you which part of [observability](info:tracing) paid off.
- **Take one change for your own system.** One write-up a week, with one concrete takeaway each, adds up fast.

## Read some papers

Many ideas in this course started as research papers, and several are readable without a machine learning background. A few worth the time, each tied to something you've built:

- "Attention Is All You Need" (Vaswani and others, 2017), the transformer paper. Skim it for the shape of the model behind [tokens](info:tokens) and [the context window](info:context-window); the details aren't needed.
- "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks" (Lewis and others, 2020), the paper that named [RAG](info:rag).
- "ReAct: Synergizing Reasoning and Acting in Language Models" (Yao and others, 2022), an early form of the reason-then-act loop in [The agent loop](info:agent-loop).
- "Lost in the Middle: How Language Models Use Long Contexts" (Liu and others, 2023), on why a bigger window isn't free ([Keeping context small](info:small-context)).
- "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena" (Zheng and others, 2023), on the biases of model graders ([Graders](info:graders)).

Don't read papers top to bottom in one go. Read the abstract, the introduction, the figures and the conclusion first, and decide whether it's worth more. Most papers deserve only that. A few deserve a careful second read, and those are the ones whose experiment you should try to reproduce on your own data, in a small way, with an eval.

Check the date and the models in every paper. A result measured on a model from three years ago is a hypothesis about today's models, not a fact.

## Build small systems

The deepest understanding in this course came from building: [the triage pipeline](info:triage-plan) and [the returns agent](info:agent-plan). Keep doing that. Ideas for next builds, each a weekend or two:

- **An eval for something you already use.** Take a feature at work, or a personal script that calls a model, collect 30 real inputs, label them, and score it. Most teams have no eval; yours will be the first.
- **RAG over documentation you know well**, with an eval of 20 questions whose answers you've checked. Then try different chunk sizes, hybrid search and reranking, and watch the score instead of guessing ([chunking](info:chunking), [retrieval and reranking](info:retrieval-reranking)).
- **An MCP server for a system you use every day**: a ticket tracker, a calendar, your team's runbooks. Design its tools for a model, not for a person ([Building an MCP server](info:mcp-server)).
- **A nightly batch job** that classifies or summarizes a backlog at half price, survives a crash, and retries what failed ([Batch processing](info:batch-processing)).
- **An agent with one irreversible action** behind an approval, with checkpoints, a budget and traces. Then try to break it: crash it mid-task, feed it an injected instruction, make a tool time out.
- **The same task on three models and three effort levels**, with cost per completed task for each. You'll learn more about choosing a model from that table than from any benchmark ([Choosing a model](info:choosing-a-model)).

Rules that make these builds worth the time:

- **Keep them small.** A few hundred lines. The goal is one idea, clearly seen.
- **Start with stubs.** Run the plumbing without an API key first, as the projects did. It catches most bugs for free.
- **Measure.** Each build should produce a number you didn't know before: a pass rate, a cost per task, a p95 latency.
- **Break them on purpose.** Hostile inputs, outages, slow tools, a model that returns nonsense. Failure behavior is the interesting part.

## Contribute to open source

The SDKs, the MCP specification and its reference servers, and many evaluation tools are open source. Contributing to them is one of the best ways to learn how they're engineered, because your work gets reviewed by people who maintain them.

Good first contributions:

- **Documentation and examples.** If something confused you, fix it. Maintainers value this, and the review teaches you the project's conventions.
- **Reproducing bugs.** Take an open issue, write a minimal reproduction, and post it.
- **Tests**, especially for edge cases and error paths.

Read the contribution guide first, and keep changes small and well described.

## Keep an experiment journal

An **experiment journal** is a running document (a folder of Markdown files is fine) where you write down what you tried and what happened. Each entry is short:

- **Question.** What you wanted to know: "Does `effort: low` hurt classification accuracy?"
- **Setup.** Model, prompt version, eval set, number of runs.
- **Result.** The numbers, with the interval, and two or three failures you read.
- **Decision.** What you changed, or why you didn't.
- **Later.** Come back after a month: did the decision hold up in production?

The "later" part is what makes it a learning tool. It builds calibration: a feel for which changes move the score and which are noise, which risks deserve attention, and how much a model update really changes. That calibration is a large part of what people mean by good judgment in this field.

## Where to go next

This course is one of several tutorials by the same author, each written to stand on its own. [The path](https://balaji1202.github.io/productengineering.info/the-path.html) shows all of them and one order to read them in. Together they cover what an applied AI full-stack systems engineer needs:

- **[systemsengineering.info](https://balaji1202.github.io/systemsengineering.info/)** covers the systems around the model: databases, queues, caches, distributed systems, and system design. The durable execution, idempotency and leases in this course's Part 2 are small instances of its subject.
- **[productengineering.info](https://balaji1202.github.io/productengineering.info/)** covers what this course deliberately left out: choosing which business problem is worth solving, the architecture of AI products, UX for AI features, and owning outcomes after launch.
- **[codingwithagents.info](https://balaji1202.github.io/codingwithagents.info/)** covers building software *with* coding agents, the other side of building software that *contains* them.
- **[java.info](https://balaji1202.github.io/java.info/)** teaches the Java language and its ecosystem, for the many backends where AI features end up living.
- **[career.info](https://balaji1202.github.io/career.info/)** covers turning these skills into a role: proposals at work, interviews and growing in the job.

And this course itself stays useful as a reference. The [glossary](info:glossary) and [Choosing a model](info:choosing-a-model) are meant to be revisited, and the articles are short enough to re-read the week you need them.

## Summary

- Keep running the loop: read, build, measure with an eval, write down.
- Follow the primary sources: release notes, migration guides, the API reference and the specifications you build on.
- Read write-ups of real systems actively: guess the cause, map it to a known pattern, and take one change for your own system.
- Read a few papers, check their dates and models, and reproduce the ones that matter on your own data.
- Build small systems with stubs first, measure them, and break them on purpose.
- Keep an experiment journal with a "later" section; it builds calibration.
- Continue with the sibling sites for systems, product, coding with agents, Java and your career.
