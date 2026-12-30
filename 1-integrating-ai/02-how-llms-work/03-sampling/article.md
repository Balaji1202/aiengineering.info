# Sampling

Send the same request twice and you'll often get two different answers. For a developer used to functions that return the same output for the same input, that's unsettling. It's not a bug. It comes from how a model produces text, and once you understand it, you'll know which tools actually give you consistency and which only look like they do.

## One token at a time

A language model is trained to do one thing: given some text, predict what comes next. Generating a reply is that prediction in a loop:

1. Read the whole context (your prompt plus anything written so far).
2. Compute a score for every token in the vocabulary: how likely it is to come next.
3. Pick one token.
4. Append it to the context and go back to step 1, until the model picks a special "end" token or reaches `max_tokens`.

Step 2 doesn't produce *an* answer; it produces a **probability distribution** over tens of thousands of possible next tokens. Suppose the model has written "Your replacement table will arrive" so far. The distribution for the next token might look like this (numbers made up for illustration):

```
" on"        44%
" within"    27%
" by"        16%
" in"        10%
" tomorrow"   4%
...
```

Step 3, choosing from that distribution, is called **sampling**. If the model always took the top token, it would be deterministic but often dull and repetitive. Instead it usually *samples*: picks at random, weighted by the probabilities. " on" wins 44% of the time, " within" 27%, and so on. Once a different token is picked, the rest of the sentence follows a different path, and you get a different answer.

## A toy sampler

You can see the whole idea in a few lines. The model's raw scores are turned into probabilities with a function called softmax, and a **temperature** setting controls how peaked the distribution is:

```ts
// Made-up scores for the next token after "Your replacement table will arrive"
const scores: Record<string, number> = {
  " on": 3.0,
  " within": 2.5,
  " by": 2.0,
  " in": 1.5,
  " tomorrow": 0.5,
};

function probabilities(scores: Record<string, number>, temperature: number): Record<string, number> {
  const entries = Object.entries(scores);
  const exps = entries.map(([, s]) => Math.exp(s / temperature));
  const sum = exps.reduce((a, b) => a + b, 0);
  return Object.fromEntries(entries.map(([token], i) => [token, exps[i] / sum]));
}

function sample(probs: Record<string, number>): string {
  let r = Math.random();
  for (const [token, p] of Object.entries(probs)) {
    r -= p;
    if (r <= 0) {
      return token;
    }
  }
  const tokens = Object.keys(probs);
  return tokens[tokens.length - 1];   // guard against rounding
}

for (const t of [0.5, 1.0, 1.5]) {
  const probs = probabilities(scores, t);
  const shown = Object.entries(probs).map(([tok, p]) => `${JSON.stringify(tok)} ${(p * 100).toFixed(0)}%`);
  console.log(`T=${t}: ${shown.join("  ")}`);
}

const counts: Record<string, number> = {};
const probs = probabilities(scores, 1.0);
for (let i = 0; i < 1000; i++) {
  const token = sample(probs);
  counts[token] = (counts[token] ?? 0) + 1;
}
console.log(counts);
```

```
T=0.5: " on" 64%  " within" 24%  " by" 9%  " in" 3%  " tomorrow" 0%
T=1: " on" 44%  " within" 27%  " by" 16%  " in" 10%  " tomorrow" 4%
T=1.5: " on" 36%  " within" 26%  " by" 18%  " in" 13%  " tomorrow" 7%
{ ' by': 155, ' on': 433, ' within': 269, ' in': 109, ' tomorrow': 34 }
```

The last line is a typical result; it changes on every run, which is the point.

- **Low temperature** sharpens the distribution: the top token wins more often. Output is more predictable and less varied.
- **High temperature** flattens it: unlikely tokens get picked more often. Output is more varied, and more likely to wander.
- **Top-p** (also called nucleus sampling) is another knob: keep only the most likely tokens whose probabilities add up to *p* (say 0.9), and sample among those. It cuts off the long tail of unlikely tokens. **Top-k** keeps only the *k* most likely tokens.

A real model does this with a vocabulary of many thousands of tokens, for every token it writes.

## Sampling settings on current Claude models

Many tutorials tell you to "set `temperature: 0` for consistent output". On the current Claude models used in this course, you can't: **the API rejects `temperature`, `top_p` and `top_k`** with a 400 error. The model's sampling is managed by the provider.

```ts
// ✗ Rejected by current Claude models
await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1000,
  temperature: 0,
  messages: [{ role: "user", content: "..." }],
});
```

With the TypeScript SDK used in this course, this doesn't even compile: the request type has no `temperature` field. Sent as raw JSON with `curl`, it comes back as a 400 error.

You'll still see these parameters in older code, in documentation for older Claude models, and at other providers. It's worth knowing what they mean, so you can read that code, and so you know what to do instead.

```smart header="Other providers"
OpenAI, Google Gemini and most open-weight model servers still accept `temperature` and `top_p` on many of their models, and some of their reasoning models restrict or ignore them. Even where `temperature: 0` is accepted, providers generally don't promise identical output for identical input: tiny numerical differences on the serving hardware can still change which token wins a close call. Treat it as "less random", never as "deterministic".
```

## How to get consistent results

Variation in wording is harmless. Variation in *decisions* (refund or no refund, `returns` or `shipping`) is what you need to control. The tools that actually work:

**1. Make the right answer obvious.** Much of the inconsistency you will see comes from an ambiguous task, not from randomness. If the prompt says "classify this email", the model has to guess what your categories mean. If it defines each category, gives examples of borderline cases, and says what to do when unsure, the probability mass piles up on one answer. [Prompt basics](info:prompt-basics) covers this.

**2. Constrain the output.** If the answer must be one of four categories, don't parse free text: use [structured outputs](info:schemas), so the response is guaranteed to match a schema with an enum of those four values. The model can still pick the wrong category, but it can't invent a fifth one or add a polite sentence around it.

**3. Move decisions into code.** "Is this order still within the 30-day return window?" isn't a question for sampling. Compute it in TypeScript and give the model the result ([Limits and choosing a model](info:model-limits) shows how).

**4. Measure.** Run the same input many times and count the answers. If a ticket gets `returns` 10 out of 10 times, you're fine. If it gets `returns` 6 times and `other` 4 times, the model is telling you the input is ambiguous under your instructions. [A first eval](info:first-eval) turns this into a habit.

```warn header="Don't build on exact output"
Never write code that depends on the exact wording of a reply: string equality on a sentence, a regex for a phrase, a snapshot test of generated text. It will pass in development and break later. Depend on structure (a schema, a tool call) and on values you validate.
```

## Variation can be useful

Randomness isn't only a problem. When you *want* options (three different subject lines for a reply, several plans for a hard task), sampling gives you diversity for free: ask several times and pick the best one, or have code or another model choose. The [evaluator-optimizer pattern](info:workflow-patterns) is built on this idea.

## Summary

- A model generates text one token at a time. For each step it computes a probability distribution over the next token and **samples** from it.
- That's why the same request can give different answers: once one different token is chosen, the rest of the reply follows a different path.
- **Temperature** sharpens or flattens the distribution; **top-p** and **top-k** cut off unlikely tokens.
- Current Claude models reject `temperature`, `top_p` and `top_k`. Other providers and older models still accept them, but even `temperature: 0` isn't a determinism guarantee.
- Get consistency from clear instructions, structured outputs, decisions made in code, and measuring with evals, not from sampling settings.
