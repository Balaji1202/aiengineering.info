```ts
type Category = "shipping" | "returns" | "billing" | "other";
const categories: Category[] = ["shipping", "returns", "billing", "other"];

// classify is injected so the routing logic can be tested without a model.
export async function route(
  email: string, classify: (email: string, hint?: string) => Promise<string>,
): Promise<{ category: Category; attempts: number }> {
  let answer = await classify(email);
  for (let attempt = 1; attempt <= 2; attempt++) {
    const category = categories.find((c) => c === answer.trim().toLowerCase().replace(/[.!]$/, ""));
    if (category) return { category, attempts: attempt };
    if (attempt === 2) break;
    answer = await classify(email, `Your last answer "${answer}" isn't one of: ${categories.join(", ")}. Reply with one of them only.`);
  }
  console.warn(`router: unusable answer "${answer}", sending to other`);
  return { category: "other", attempts: 2 };
}

const replies = (...answers: string[]) => { let i = 0; return async () => answers[Math.min(i++, answers.length - 1)]; };

console.log(await route("Where is my sofa?", replies("Shipping.")));
console.log(await route("Refund please", replies("Returns / billing", "returns")));
console.log(await route("Hello?", replies("I'm not sure", "general")));
```

```
{ category: 'shipping', attempts: 1 }
{ category: 'returns', attempts: 2 }
router: unusable answer "general", sending to other
{ category: 'other', attempts: 2 }
```

Normalizing obvious formatting differences costs nothing; a retry costs a call, so it's limited to one. The warning is the important part: if it fires often, the classifier's prompt needs work, or the router should use structured outputs with an enum so off-list answers can't happen ([Schemas](info:schemas)). Count `attempts` in your metrics for the same reason.
