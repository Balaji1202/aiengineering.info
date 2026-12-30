# An introduction to AI engineering

Large language models (LLMs) can read a customer's email and tell what they want, pull an order number out of a messy paragraph, answer questions from a policy document, write a reply in the right tone, and decide which of your APIs to call next. Each of those used to need its own machine-learning project, with training data and a specialist team. Now each one starts as an HTTP request.

That doesn't make AI features easy to build well. A model call that works in a demo can misread one ticket in twenty, invent a delivery date, cost ten times what you expected, or follow instructions hidden in a customer's email. Turning "it works on my laptop" into "it runs our support queue" is an engineering problem, and it's the subject of this tutorial.

## What an applied AI engineer does

An **applied AI engineer** builds software systems around models that someone else trained. The work looks like this:

- **Integrating models into business systems.** Calling an LLM API from a service, giving it the right data, and turning its output into typed values the rest of the system can trust.
- **Connecting models to tools and data.** Letting a model look up an order, search a policy, or create a return label, through tool calling, retrieval (RAG) and the Model Context Protocol.
- **Designing workflows and agents.** Deciding which steps are fixed code, which are a single model call, and which need an agent that plans and acts in a loop, and knowing when an agent is the wrong answer.
- **Measuring quality.** Building eval sets from real inputs, scoring outputs, and catching regressions when a prompt or model changes.
- **Running it in production.** Tracing, cost and latency control, durable execution, failure recovery, security against prompt injection, and human approval for risky actions.

It's closer to backend engineering than to data science. You'll spend more time on schemas, retries, idempotency and tests than on anything with "neural" in its name.

## LLM applications vs machine learning engineering

The two are often confused, so it's worth being precise:

| | Machine learning engineering | Applied AI engineering |
|---|---|---|
| Main activity | Training and tuning models | Building systems that use trained models |
| Inputs | Datasets, features, GPUs | Prompts, context, tools, APIs |
| Core skills | Statistics, model architectures, training pipelines | Software design, APIs, data handling, evaluation, operations |
| Typical output | A model | A product feature or an automated workflow |
| Main risks | Poor generalization, data drift | Wrong answers, injection, runaway cost, unsafe actions |

This course covers the right-hand column. It doesn't cover training or fine-tuning models, or the math inside them. You'll learn enough about how models work to use them well ([How LLMs work](info:tokens)), and no more.

## What you'll be able to do

By the end of the course you will be able to:

- Call an LLM API correctly: messages, streaming, errors, rate limits and retries.
- Get **structured, validated output** from a model, and repair it when it's wrong.
- Give a model **tools** and run the tool loop safely.
- Decide **what goes into the context window**, and keep it small and cacheable.
- Build **retrieval** over your own documents with embeddings, vector search and reranking, and know when RAG doesn't help.
- Build and use **MCP** servers and clients.
- Write an **agent loop** with planning and sound stopping conditions, and choose between an agent and a plain workflow.
- Build **evals** from real data, with code graders and LLM judges, and run them in CI.
- Operate agents in production with **tracing, cost tracking, checkpoints, durable execution, idempotent tools, failure recovery, least privilege, prompt-injection defenses and human approvals**.

You'll do all of it by building two real systems, described below.

## Who this course is for

You can program in some language, and you know what an HTTP request and JSON are. Some experience with databases and tests helps. You don't need any background in AI or machine learning. If you've used a chat assistant and wondered how to build something like it into a product, you're in the right place.

All examples are in **TypeScript**, because the official SDKs, the MCP reference implementation and most AI tooling ship TypeScript first. [TypeScript essentials](info:typescript-essentials) covers the part of the language the course uses.

Examples call **Claude** through Anthropic's official SDK. The concepts transfer to every major provider: where OpenAI or Google Gemini differ in a way that matters, a note says so.

This tutorial covers building AI into software. Deciding which problem to solve with AI, and designing the product around it, is a separate subject: [productengineering.info](https://balaji1202.github.io/productengineering.info/) covers it if you want to go further.

## How the course is organized

The course is in three parts. Each article is short, introduces one idea, builds on the ones before it, and has runnable code. Most end with tasks.

**Part 1: Integrating AI into applications.** How LLMs work, calling the API, prompting, structured outputs, tool calling, context engineering, embeddings, RAG, MCP, the basics of agents, and your first eval. It ends with **Project 1: a support-ticket triage pipeline** that classifies incoming emails, extracts the order ID, looks up the order with a tool, retrieves the relevant policy, drafts a reply, and routes it to a human for review, with an eval set to prove it works.

**Part 2: Building reliable agents.** What changes when a model takes actions in a loop, in production: evals in depth, observability, state and memory, durable execution, failure recovery, permissions, security, human-in-the-loop, cost and latency, and system design, including when *not* to use an agent. It ends with **Project 2: a returns agent** that handles a return end to end (looking up the order, checking the policy, creating a label, issuing a refund that needs a manager's approval over $100, and emailing the customer) with checkpoints, tracing, regression evals in CI, and defenses against prompt injection.

**Part 3: Additional articles.** [Deployment](info:deploying), [testing](info:testing-llm-code), [governance](info:governance), and reference material such as [choosing a model](info:choosing-a-model) and a [glossary](info:glossary). Read these when you need them.

Part 1 teaches you to build an AI feature. Part 2 teaches you to trust it.

## The running example: Larkspur Home

Examples and tasks follow one fictional company, **Larkspur Home**, an online store that sells furniture and home goods. It has orders (`A-10234`), customers (Maya Chen, whose oak side table arrived with a cracked leg), a support inbox full of tickets (`T-5512`), and a return policy:

- Returns are accepted within 30 days of delivery.
- Damaged or defective items get a free return label and a replacement or refund.
- Items marked "final sale" can't be returned.
- Refunds go to the original payment method in 5–10 business days.
- Refunds over $100 need a human manager's approval.
- Shipping within the US takes 3–7 business days.

Those six rules come back again and again: as documents to retrieve, as tools to call, as limits to enforce in code, and as test cases. Using one business throughout means that by Project 2 you'll know the domain as well as the techniques.

## How to use this course

- **Read in order**, at least through Part 1. Later articles assume earlier ones and link back instead of repeating them.
- **Run the code.** Every example is meant to run as shown. Change it and see what happens.
- **Do the tasks.** They're where the learning sticks. Try before you read the solution.
- **Expect different output.** Models don't return the same text twice. When an article shows model output, it's a typical result; yours will be worded differently.
- **Mind the cost.** Calling a model costs money. The examples are small, but [Project setup](info:setup) shows you how to set a spending limit before you start.

## What this course is not

- **Not a machine-learning course.** No training, fine-tuning, or model internals beyond what an engineer needs.
- **Not a prompt cookbook.** Prompting matters and has its own chapter, but most reliability comes from the system around the prompt: schemas, tools, retrieval, evals, and code that checks what the model did.
- **Not a framework tutorial.** We use the provider's SDK and a few small libraries, and build the loops ourselves, so you understand what agent frameworks do for you and can choose one with your eyes open.
- **Not hype.** Models are powerful and fallible. Where something depends on the model or the task, we say so and show you how to measure it.

## Summary

- An applied AI engineer builds production systems around trained models: integration, tools and data, workflows and agents, evaluation, and operations.
- It's software engineering, not model training.
- Part 1 teaches you to integrate LLMs and ends with a support-ticket triage pipeline; Part 2 teaches you to make agents reliable and ends with a production returns agent; Part 3 covers deployment, testing, governance and reference.
- Examples are in TypeScript with the Claude API, with notes where other providers differ, and follow one business, Larkspur Home.
- Read in order, run the code, do the tasks, and set a spending limit first.
