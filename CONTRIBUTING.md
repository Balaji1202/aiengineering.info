# Contributing

Thanks for helping. Every improvement, however small, makes the tutorial better for the next reader.

## Ways to help

- **Fix mistakes**: typos, wrong output, outdated API usage. AI APIs change fast, so "this no longer works" reports are especially valuable.
- **Improve explanations**: if something confused you, it will confuse others.
- **Add tasks**: exercises with solutions are the most valuable part of each article.
- **Write new articles**: open an issue first describing the topic and where it fits, so we can agree on scope.

## Workflow

1. Fork the repository and create a branch.
2. Make your change.
3. Run `python3 tools/build.py` and check your page in the preview (see the README). The build must pass.
4. Run any code you added or changed. Every example should type-check, and every example that doesn't need an API key should run and print what the article shows.
5. Open a pull request with a short description of what you changed and why.

## File format

### Parts and sections

Each part (top-level folder) and each section has an `index.md` whose first line is its title:

```markdown
# Tool calling
```

A part's `index.md` may also have a short introduction paragraph after the title.

### Articles

An article is a folder named `NN-slug` containing `article.md`. The number sets the order within the section; the slug must be unique across the whole tutorial.

`article.md` starts with the title as a level-1 heading. Use `##` and `###` for headings inside the article.

### Tasks

A task is a folder inside the article folder, named `N-task-name`, with two files.

`task.md` starts with metadata, a `---` line, then the task:

```markdown
importance: 5

---

# Count the tokens

You have a support ticket...
```

`importance` goes from 1 to 5 and says how much the task matters for understanding the article.

`solution.md` contains the solution, without a title.

### Links between articles

Link to another article by its slug, with the `info:` prefix:

```markdown
See [the tool loop](info:tool-loop) and [its summary](info:tool-loop#summary).
```

Don't link with file paths or `.html` names: `info:` links keep working when articles move.

### Code

Use fenced code blocks with a language: `ts`, `json`, `bash`, `sql`, `yaml`, `text`. Show output in a block without a language, or in a comment after the line:

```ts
console.log(response.usage.input_tokens);   // 14
```

### Callouts

For a side note or a warning, use a `smart` or `warn` block, with an optional header:

````markdown
```smart header="Other providers"
OpenAI and Gemini use different field names for the same idea.
```

```warn
Never put an API key in source code.
```
````

## Writing style

The tutorial is written for **developers who are new to AI engineering**. They can program in some language and know what an HTTP request and JSON are; they don't yet know what a token, an embedding or an eval is. Don't appeal to the reader's background ("if you know Java..."): either an earlier article covers an idea, so link it, or explain it from basic programming knowledge.

- **One idea at a time.** Introduce a concept, show a small example, then explain it. Don't use a concept before the article that introduces it; if you must, link forward to it.
- **Short sentences, plain words.** Prefer "use" to "utilize".
- **Examples over prose.** A ten-line example usually beats a paragraph. Make examples realistic: support tickets, orders, refunds, policy documents, not `foo` and `bar`.
- **Show the output.** Model output varies from run to run; when you show it, say it's a typical result.
- **Explain why, not only how.** Say what problem a technique solves, and what it costs, before showing it.
- **Point out traps.** Common mistakes deserve a `warn` callout.
- **Engineering, not hype.** Prefer measured claims. When something depends on the model or the task, say so and show how to measure it.
- **End with a summary.** A `## Summary` section with a few bullet points closes each article.
- **Neutral and timeless.** Avoid "recently", "new" and "currently" unless tied to a date or version. Keep model names in one place in each example so they are easy to update.
- **American English spelling**, sentence-case headings, and the Oxford comma.

## Code style for examples

- TypeScript, run directly with Node.js 24 or later: `node example.ts`. Node runs TypeScript by stripping the types, so use only erasable syntax: no `enum`, no `namespace`, no constructor parameter properties. Import local files with their `.ts` extension.
- ES modules (`"type": "module"` in `package.json`), top-level `await`, 2-space indentation, double quotes, semicolons.
- Call Claude through the official SDK, `@anthropic-ai/sdk`. Read API keys from the environment, never from source code.
- Keep examples as short as possible but complete enough to run. When an example is a fragment, the surrounding code should be obvious.

## Code of conduct

Be kind and assume good intent. Review comments are about the text, not the person. Newcomers to AI engineering are especially welcome as contributors: if something was hard for you to learn, your perspective is exactly what an article needs.
