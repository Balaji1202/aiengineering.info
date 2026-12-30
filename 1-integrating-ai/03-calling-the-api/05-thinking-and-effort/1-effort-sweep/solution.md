```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const tickets = [
  { email: "My sofa was supposed to arrive last Tuesday. Where is it?", expected: "shipping" },
  { email: "I was charged twice for order A-10871.", expected: "billing" },
  { email: "The lamp I got doesn't match my room. How do I send it back?", expected: "returns" },
  { email: "Do you sell gift cards?", expected: "other" },
  { email: "The mirror arrived shattered. I want my money back.", expected: "returns" },
];

const efforts = ["low", "medium"] as const;

for (const effort of efforts) {
  let correct = 0;
  let outputTokens = 0;
  const start = performance.now();

  for (const { email, expected } of tickets) {
    const response = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 4000,
      output_config: { effort },
      messages: [{
        role: "user",
        content: `Classify this support email into exactly one category: shipping, returns, billing or other.
Reply with the category name only, in lowercase.

Email:
${email}`,
      }],
    });

    const answer = response.content
      .filter((block) => block.type === "text")
      .map((block) => block.text)
      .join("")
      .trim();

    if (answer === expected) correct++;
    outputTokens += response.usage.output_tokens;
  }

  const seconds = ((performance.now() - start) / 1000).toFixed(1);
  console.log(`${effort.padEnd(6)} correct ${correct}/${tickets.length}, output tokens ${outputTokens}, ${seconds} s`);
}
```

A typical result:

```
low    correct 5/5, output tokens 61, 6.8 s
medium correct 5/5, output tokens 212, 9.4 s
```

On easy tickets both levels are right, and `low` uses fewer tokens and less time. For a high-volume classifier, that points to `low`.

But five tickets is far too few to be confident. The hard cases are the ones that matter: "the mirror arrived shattered, I want my money back" could be `returns` or `billing`, and an ambiguous ticket is where more effort might help. To decide properly you'd want dozens of real tickets, including tricky ones, and you'd run each level more than once, because answers vary. That's exactly what [A first eval](info:first-eval) builds.

Also note that the classifier may not need Opus at all; a smaller model at `low` effort can be cheaper still. [Choosing a model](info:choosing-a-model) covers that comparison.
