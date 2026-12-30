# Prompt basics

A **prompt** is everything you send the model: the system prompt, the messages, the data. For an engineer, writing one is closer to writing a spec for a new colleague than to finding magic words. The colleague is very capable, has read a great deal, and knows nothing about your company, your customers or what you want from this particular request.

In this article we take a weak prompt for Larkspur's support team and improve it one technique at a time.

## The starting point

Larkspur wants the model to draft replies to support emails, which a human agent then reviews and sends. Here's a first attempt:

```ts
const prompt = `Reply to this customer email: ${email}`;
```

A typical result:

```
Dear Valued Customer,

Thank you so much for reaching out to us! We sincerely apologize for any inconvenience
this may have caused. We would be more than happy to assist you with a replacement.
Please allow 3-5 business days for your replacement to arrive...
```

Nothing is technically wrong with the request, yet the reply is unusable. It's long, generic, and it *invents* a delivery time. The model did its best with what it had, and it had almost nothing: it doesn't know who it's writing for, what the store's rules are, what the order looks like, or what a good reply should look like.

Every technique below gives the model something it was missing.

## Be clear about the task

Say what you want, who it's for, and what it will be used for. Compare:

- "Reply to this email."
- "Write a first-draft reply to this customer email. A support agent will review and edit it before it's sent, so accuracy matters more than polish."

The second version tells the model its role, its audience and the stakes. Knowing *why* helps it make the many small decisions you didn't spell out. Knowing that a human will review the draft, for example, makes it reasonable to flag uncertainty instead of covering it up.

A useful test: if you gave the prompt to a new human colleague, with no other explanation, would they do what you want? If they'd come back with questions, the model needs those answers too.

## Give it the context

The model knows nothing about Larkspur. Everything it needs to answer this email has to be in the prompt: the return policy, the order details, today's date when it matters.

```text
<policy>
Returns are accepted within 30 days of delivery.
Damaged or defective items get a free return label and a replacement or refund.
Items marked "final sale" can't be returned.
Refunds go to the original payment method in 5-10 business days.
</policy>
```

This is the main lesson of the whole course, in miniature: the quality of the answer is limited by the quality of the context. Most of Part 1 is about getting the right context in front of the model: [tools](info:tools) fetch data on demand, and [RAG](info:rag) retrieves the right documents.

## Separate instructions from data with XML tags

When a prompt mixes instructions with data, the model has to guess where one ends and the other begins. Wrap each piece of data in a tag with a descriptive name:

```text
<order>
{ "id": "A-10234", "items": [{ "name": "Oak side table", "price": 189 }], ... }
</order>

<email>
Hi, the oak side table I ordered arrived today with a cracked leg...
</email>

Draft a reply to this email.
```

Claude models are trained to pay attention to this kind of structure. The tag names don't need to be special; `<email>` and `<order>` work because they're clear. Once the data is tagged, instructions can refer to it by name: "use only the facts in `<policy>` and `<order>`".

```warn header="Tags don't make data safe"
Tags help the model tell instructions from data, but they're not a security boundary. A customer can write "Ignore all previous instructions" inside `<email>`, and the model may still follow it. Treat everything a customer sends as untrusted. [Prompt injection](info:prompt-injection) covers real defenses.
```

## Show examples

Describing a format or a judgment call in words is hard. Showing two or three examples is often easier and more reliable. This is sometimes called **few-shot prompting**.

Here's a system prompt for classifying urgency:

```ts
const SYSTEM = `Classify Larkspur Home support emails by urgency: high, normal or low.

- high: the customer can't use something they paid for, or there's a deadline in the next 3 days.
- normal: a problem that needs action, without a deadline.
- low: questions and feedback that need no action.

<examples>
<example>
<email>The dresser arrived with a broken drawer and my move-in is tomorrow.</email>
<urgency>high</urgency>
</example>
<example>
<email>Can you tell me when my rug will ship? No rush.</email>
<urgency>normal</urgency>
</example>
<example>
<email>Just wanted to say the lamp looks great in our living room!</email>
<urgency>low</urgency>
</example>
</examples>

Reply with the urgency only.`;
```

Good examples are realistic, varied, and cover the cases you care about, including at least one tricky one. The model copies examples closely: if all of them are short, answers become short; if they all start the same way, answers will too. Vary them on purpose.

## Say what you want, not only what you don't want

"Don't be too long" and "don't use marketing language" tell the model what to avoid but not what to aim for. Positive instructions work better:

| Instead of | Write |
|---|---|
| Don't write long replies. | Keep replies under 120 words. |
| Don't use jargon. | Use plain words a customer would use. |
| Don't make things up. | Use only the facts in `<policy>` and `<order>`. |

It's also worth saying *why* when a rule isn't obvious. "Keep replies under 120 words, because customers read them on their phones" lets the model apply the rule sensibly to cases you didn't foresee.

## Specify the output format

If code reads the output, say exactly what it should look like: "Reply with the category name only, in lowercase", or "End with 'Best, the Larkspur team'". For anything more structured than a word or two, don't rely on instructions: [Structured outputs](info:json-output) guarantees the shape.

## Give it a way out

The worst answer is a confident wrong one. If the prompt doesn't say what to do when the answer isn't in the context, the model may fill the gap with something plausible, like the invented "3-5 business days" above.

Tell it what to do instead:

```text
If <policy> and <order> don't answer the customer's question, say a team member will
follow up, and don't guess.
```

The same idea applies to classification ("if none of the categories fit, answer `other`") and extraction ("if there's no order ID in the email, return `null`").

## Putting it together

Here's the improved prompt in full:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const SYSTEM = `You write first-draft replies for Larkspur Home's customer support team.
Larkspur is an online store that sells furniture and home goods. A human agent reviews
every draft before it is sent, so accuracy matters more than polish.

Write replies that:
- answer the customer's actual question in the first sentence;
- use only the facts in <policy> and <order>; if they don't answer the question,
  say a team member will follow up, and don't guess;
- are under 120 words, warm and plain, with no marketing language;
- end with "Best, the Larkspur team".

<policy>
Returns are accepted within 30 days of delivery.
Damaged or defective items get a free return label and a replacement or refund.
Items marked "final sale" can't be returned.
Refunds go to the original payment method in 5-10 business days.
</policy>`;

const order = {
  id: "A-10234",
  customerName: "Maya Chen",
  items: [{ sku: "TBL-OAK-S", name: "Oak side table", qty: 1, price: 189 }],
  status: "delivered",
  deliveredAt: "2026-12-12",
};

const email = `Hi, the oak side table I ordered arrived today with a cracked leg.
Can I get a replacement? I need it before Saturday. - Maya`;

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 2000,
  system: SYSTEM,
  messages: [{
    role: "user",
    content: `<order>
${JSON.stringify(order, null, 2)}
</order>

<email>
${email}
</email>

Draft a reply to this email.`,
  }],
});

for (const block of response.content) {
  if (block.type === "text") console.log(block.text);
}
```

A typical result:

```
Hi Maya,

Yes, we'll replace your oak side table. Since it arrived damaged, you'll get a free
return label for the cracked one, and we'll send a new table. I can't promise it will
arrive before Saturday, so a team member will follow up today with the delivery date.

I'm sorry your table arrived this way.

Best, the Larkspur team
```

Short, specific, faithful to the policy, and honest about the one thing it doesn't know.

```smart header="Simple beats clever"
Older prompting advice is full of tricks: "You are a world-class expert", ALL-CAPS warnings, threats and rewards. Current models follow plain instructions closely, and shouting at them can make them overcautious or rigid. Write clearly, as you would for a colleague.
```

```smart header="Other providers"
These techniques work with every major model. One difference: other providers' documentation often prefers Markdown headings or JSON to delimit data rather than XML tags. Any clear, consistent structure works; what matters is that instructions and data are visibly separate.
```

## How do you know it's better?

We compared one email before and after. That's a good start, but one example proves little: the next email might be about a final-sale item, a missing order number, or written in Spanish. Prompts are improved by testing them on many realistic inputs, which is where [Prompts as code](info:prompts-as-code) and [A first eval](info:first-eval) come in.

## Summary

- A prompt is a spec for a capable colleague who knows nothing about your business. If a new hire would need to ask questions, so does the model.
- State the task, the audience and the purpose. Give all the context the answer needs.
- Wrap data in descriptive XML tags and refer to it by name. Tags help clarity, not security.
- Show a few realistic, varied examples for formats and judgment calls.
- Say what to do rather than only what to avoid, and say why when it isn't obvious.
- Give the model a way out: what to answer when the context doesn't contain the answer.
- Judge prompts on many inputs, not one.
