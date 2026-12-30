```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const email = "The lamp I bought arrived fine, but the shade is a different color than the photo. What can I do?";

const answers: Record<string, number> = {};

for (let i = 0; i < 10; i++) {
  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1000,
    messages: [{
      role: "user",
      content: `Classify this support email into exactly one category: shipping, returns, billing or other.
Reply with the category name only, in lowercase.

<email>
${email}
</email>`,
    }],
  });

  const text = response.content
    .filter((block) => block.type === "text")
    .map((block) => block.text)
    .join("")
    .trim();

  answers[text] = (answers[text] ?? 0) + 1;
}

console.log(answers);
```

A typical result:

```
{ returns: 9, other: 1 }
```

Your counts may differ. This email is genuinely borderline: the item arrived, but it doesn't match the listing. Is that a return, or a product question?

If the answers are split, don't reach for a sampling setting. The model is telling you the instructions don't decide this case. Fix the instructions: define each category ("returns: the customer wants to send an item back, or the item is damaged, defective or not as described"), and add a borderline example or two. Then run the count again and check that the split is gone. [Prompt basics](info:prompt-basics) and [A first eval](info:first-eval) build on this.

Running the loop costs ten requests. That's the price of a measurement, and it's far cheaper than guessing.
