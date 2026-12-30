# Glossary

The terms used in this tutorial, from A to Z. Each one links to the article that introduces it. Definitions are short on purpose: follow the link for the full story.

## A

**[AbortController](info:timeouts-partial-failure)**: the standard JavaScript way to cancel an in-flight operation, such as a model request whose result is no longer needed.

**[Adaptive thinking](info:thinking-and-effort)**: the thinking mode of current Claude models, where the model decides for each request how much to reason before answering.

**[Agent](info:agent-loop)**: a model that uses tools in a loop, deciding its own next step from the results, until the task is done. Compare *workflow*.

**[Approval gate](info:approvals)**: a point where an agent pauses and waits for a human to approve a risky action, such as a refund over $100.

**[Assistant message](info:messages)**: a message with the role `assistant`: something the model said earlier in the conversation.

**[Audit log](info:governance)**: an append-only record of what an AI system did, when, and on whose behalf.

## B

**[Batch processing](info:long-running-tasks)**: sending many requests to be processed asynchronously, at a lower price, with results collected later. Results can come back in any order, so each request carries a `custom_id`.

**[BM25](info:retrieval-reranking)**: a classic keyword-ranking algorithm, used alongside vector search in hybrid retrieval.

## C

**[Chunking](info:chunking)**: splitting documents into smaller pieces before embedding them, so retrieval can return just the relevant part.

**[Checkpoint](info:checkpoints)**: a saved snapshot of an agent's progress, so it can resume after a crash instead of starting over.

**[Citation](info:rag)**: a reference from part of an answer to the source passage that supports it.

**[Compaction](info:small-context)**: replacing older parts of a long conversation with a summary, to keep the context small.

**[Compensation](info:compensation)**: an action that undoes an earlier, completed step when a later step fails, such as cancelling a return label when the refund fails. See also *saga*.

**[Content block](info:first-request)**: one typed piece of a message's content: `text`, `thinking`, `tool_use`, `tool_result`, `image`, `document` and others.

**[Context engineering](info:what-the-model-sees)**: deciding what goes into the model's context (instructions, data, tools, history), in what order, and what stays out.

**[Context window](info:context-window)**: the maximum number of tokens a model can handle in one request, input and output together.

**[Conversation state](info:conversation-vs-task-state)**: the message history sent to the model. Compare *task state*.

**[Cosine similarity](info:vector-search)**: a measure of how closely two vectors point in the same direction; the usual way to compare embeddings.

## D

**[Data leakage](info:data-leakage)**: sensitive data reaching a place it shouldn't: a log, another customer, or an attacker through a tool call or a link.

**[Durable execution](info:resume)**: running long tasks so they survive crashes and restarts, by recording progress and replaying from the last completed step.

## E

**[Effort](info:thinking-and-effort)**: the `output_config.effort` setting (`low` to `max`) that controls how much work the model puts into a response, and so its cost and latency.

**[Elicitation](info:mcp)**: an MCP feature that lets a server ask the user for more information through the client.

**[Embedding](info:embeddings)**: a list of numbers (a vector) that represents the meaning of a piece of text, so similar texts get similar vectors.

**[Escalation](info:escalation)**: handing a task from the AI system to a human, with enough context for the human to take over.

**[Eval](info:first-eval)**: a repeatable test of an AI feature's behavior: a set of inputs, the expected outputs or criteria, and a way to score the results.

**[Eval dataset](info:eval-datasets)**: the set of test cases an eval runs on, ideally built from real inputs.

**[Evaluator-optimizer](info:workflow-patterns)**: a workflow pattern where one model call produces output and another critiques it, in a loop, until it's good enough.

## F

**[Fallback](info:fallbacks)**: what the system does when the preferred path fails: another model, a cached answer, a simpler mode, or a human.

**[Few-shot prompting](info:prompt-basics)**: including a few examples of inputs and desired outputs in the prompt.

## G

**[Grader](info:graders)**: the part of an eval that scores an output: code (exact match, schema checks), a model (LLM-as-judge), or a human.

**[Grounding](info:rag)**: instructing the model to base its answer only on provided sources, and to say so when they don't contain the answer.

## H

**[Hallucination](info:model-limits)**: a confident, plausible-sounding output that isn't true.

**[HNSW](info:vector-search)**: Hierarchical Navigable Small World, a common index for fast approximate vector search.

**[Human-in-the-loop](info:approvals)**: a design where people review, approve or take over parts of an AI system's work.

**[Hybrid search](info:retrieval-reranking)**: combining keyword search and vector search, then merging the results.

## I

**[Idempotency](info:idempotency)**: the property that doing an operation twice has the same effect as doing it once. Essential for any step that might be retried.

**[Idempotency key](info:idempotency)**: a unique ID sent with a side-effecting request, so the receiver can recognize and ignore duplicates.

**[Indirect prompt injection](info:prompt-injection)**: instructions hidden in content the model reads, such as an email, a web page or a tool result, rather than typed by the user.

## K

**[Knowledge cutoff](info:model-limits)**: the date after which a model has no training data, so it doesn't know about later events.

## L

**[Large language model (LLM)](info:intro)**: a model trained to predict the next token of text, which can follow instructions, write, summarize, classify and use tools.

**[Least privilege](info:least-privilege)**: giving each component, tool and agent only the permissions it needs for its task.

**[LLM-as-judge](info:graders)**: using a model, with a rubric, to grade another model's output.

## M

**[`max_tokens`](info:first-request)**: the request field that caps how many tokens the model may write in one response, thinking included.

**[MCP (Model Context Protocol)](info:mcp)**: an open protocol for connecting AI applications to tools and data through a standard interface of servers and clients.

**[MCP client](info:mcp-client)**: the part of an AI application that connects to MCP servers and passes their tools to the model.

**[MCP server](info:mcp-server)**: a program that exposes tools, resources and prompts over MCP.

**[Memory](info:memory)**: information an agent stores and retrieves across conversations, beyond what's in the current context.

**[Message](info:messages)**: one turn in a conversation, with a `role` (`user` or `assistant`) and `content`.

**[Multi-agent system](info:multi-agent)**: a design where several agents, often an orchestrator and subagents, work on parts of a task.

## O

**[Observability](info:tracing)**: being able to see what a system did and why, from its traces, logs and metrics.

**[OpenTelemetry](info:tracing)**: an open standard and set of libraries for traces, metrics and logs.

**[Orchestrator-workers](info:workflow-patterns)**: a pattern where one model call splits a task and hands the parts to other calls.

**[Output repair](info:output-repair)**: fixing invalid model output, typically by sending the validation error back to the model and asking again.

## P

**[p50 / p95](info:cost-latency-tracking)**: the 50th and 95th percentile of a measurement such as latency: half of requests are faster than p50, 95% faster than p95.

**[pgvector](info:vector-search)**: a PostgreSQL extension that adds a vector type and similarity search.

**[PII](info:data-leakage)**: personally identifiable information, such as names, emails, addresses and phone numbers.

**[Planning](info:planning)**: having the model lay out the steps of a task before, or while, carrying them out.

**[Prefill](info:messages)**: ending the message list with a partial `assistant` message to steer the answer. Not supported on current Claude models.

**[Prompt](info:prompt-basics)**: everything sent to the model: system prompt, messages, tools and data.

**[Prompt caching](info:prompt-caching)**: reusing the processed start of a prompt across requests, so repeated content costs less and is processed faster.

**[Prompt injection](info:prompt-injection)**: text that tries to make the model follow the attacker's instructions instead of yours.

**[Prompt template](info:prompts-as-code)**: a function that builds a prompt from typed inputs, versioned and tested like other code.

## R

**[RAG (retrieval-augmented generation)](info:rag)**: retrieving relevant documents and putting them in the prompt so the model can answer from them.

**[Rate limit](info:api-errors)**: a cap on requests or tokens per minute. Exceeding it returns HTTP 429.

**[Recall@k](info:retrieval-reranking)**: the share of relevant documents that appear in the top *k* retrieval results.

**[Reciprocal rank fusion](info:retrieval-reranking)**: a simple way to merge ranked lists from several searches into one.

**[Refusal](info:api-errors)**: a response where the model declines the request, signaled by `stop_reason: "refusal"`.

**[Regression testing](info:regression-testing)**: running evals on every change to catch behavior that got worse.

**[Request ID](info:api-errors)**: the unique ID of an API request, returned with every response and error. Log it.

**[Reranking](info:retrieval-reranking)**: re-scoring retrieved candidates with a slower, more accurate model to improve the final order.

**[Retry](info:api-errors)**: sending a failed request again, usually after a delay that grows each time (exponential backoff).

**[Role](info:messages)**: who a message is from: `user` or `assistant`.

**[Routing](info:workflow-patterns)**: classifying an input first and sending it to the model, prompt or handler best suited to it.

## S

**[Saga](info:compensation)**: a sequence of steps where each completed step has a compensating action, so a failed sequence can be undone.

**[Sampling](info:sampling)**: how a model picks each next token from a probability distribution, which is why outputs vary between runs.

**[Sandbox](info:sandboxing)**: an isolated environment for running untrusted code, such as code written by a model, with limited access to files, network and resources.

**[Schema](info:schemas)**: a formal description of a data shape (JSON Schema, or a Zod schema in TypeScript) used to constrain and validate model output and tool input.

**[Server-sent events (SSE)](info:streaming)**: the HTTP format used to stream responses as a series of small events.

**[Span](info:tracing)**: one timed operation within a trace, such as a single model call or tool call.

**[Stateless API](info:context-window)**: an API that keeps nothing between requests. You send the full conversation each time.

**[Stop reason](info:first-request)**: the `stop_reason` field that says why the model stopped: `end_turn`, `max_tokens`, `tool_use`, `refusal` and others.

**[Stopping condition](info:stopping-conditions)**: a rule that ends an agent loop: task done, too many turns, budget spent, or no progress.

**[Streaming](info:streaming)**: receiving the response piece by piece as it's generated, instead of all at once.

**[Strict tool use](info:tool-design)**: `strict: true` on a tool definition, which makes the model's tool inputs match the schema.

**[Structured outputs](info:json-output)**: getting model output in a machine-readable shape, such as JSON that matches a schema.

**[Subagent](info:multi-agent)**: an agent started by another agent to handle a subtask in its own, separate context.

**[System prompt](info:messages)**: the `system` field: instructions and context that apply to the whole conversation.

## T

**[Task state](info:conversation-vs-task-state)**: your own record of a task's progress (order ID, steps done, decisions), stored in your database rather than in the message history.

**[Temperature](info:sampling)**: a sampling setting that controls randomness. Current Claude models don't accept it; some other providers do.

**[Thinking](info:thinking-and-effort)**: reasoning the model writes before its answer, returned as `thinking` blocks and billed as output tokens.

**[Time to first token (TTFT)](info:streaming)**: the time from sending a request until the first output arrives. Streaming improves how fast a response feels by showing output from this point on.

**[Token](info:tokens)**: the unit models read and write, roughly a word or part of a word. Limits and prices are counted in tokens.

**[Tool](info:tools)**: a function you describe to the model so it can ask your code to run it. The model never runs code itself.

**[Tool choice](info:tool-design)**: the `tool_choice` setting that controls whether the model may or must call tools.

**[Tool loop](info:tool-loop)**: the cycle of model requests a tool, your code runs it and returns a `tool_result`, and the model continues, until it's done.

**[Tool poisoning](info:mcp-tool-design)**: an attack where a malicious tool description or result manipulates the model.

**[Tool result](info:tool-loop)**: a `tool_result` block that returns a tool's output (or an error, with `is_error`) to the model.

**[Tool runner](info:tool-loop)**: an SDK helper that runs the tool loop for you.

**[Trace](info:tracing)**: the record of everything that happened during one request or task, made of nested spans.

**[Transport](info:mcp)**: how MCP messages travel between client and server: stdio for local servers, Streamable HTTP for remote ones.

## U

**[Usage](info:first-request)**: the `usage` field of a response, with the input and output token counts you're billed for.

**[User message](info:messages)**: a message with the role `user`: input to the model, from a person or from your code.

## V

**[Vector search](info:vector-search)**: finding the stored embeddings most similar to a query embedding.

## W

**[Workflow](info:workflows-vs-agents)**: a system where model calls and tools run along paths your code defines in advance. Compare *agent*.

**[Workflow patterns](info:workflow-patterns)**: common workflow shapes: prompt chaining, routing, parallelization, orchestrator-workers and evaluator-optimizer.
