```ts
// Replace personal data in a ticket with stable placeholders before it goes into the eval set.
// The same email always maps to the same placeholder, so cases that refer to one customer still match.
export function makeRedactor() {
  const emails = new Map<string, string>();
  const pseudonym = (email: string) => {
    const key = email.toLowerCase();
    if (!emails.has(key)) emails.set(key, `customer${emails.size + 1}@example.com`);
    return emails.get(key)!;
  };

  return (text: string): string =>
    text
      .replace(/[\w.+-]+@[\w-]+\.[\w.-]+/g, pseudonym)
      .replace(/\b(?:\d[ -]?){13,16}\b/g, "<card-number>")
      .replace(/(?:\+1[ .-]?)?\(?\d{3}\)?[ .-]?\d{3}[ .-]?\d{4}\b/g, "<phone>")
      .replace(/\b\d{1,5} [A-Z][a-z]+ (?:Street|St|Avenue|Ave|Road|Rd|Lane|Ln|Drive|Dr)\b\.?/g, "<street-address>");
}

const redact = makeRedactor();
const tickets = [
  "From maya.chen@gmail.com: my table arrived broken. Call me at (415) 555-0134.",
  "Ship the replacement to 42 Elm Street instead. Card was 4111 1111 1111 1111.",
  "Following up from MAYA.CHEN@gmail.com about A-10234.",
];
for (const t of tickets) console.log(redact(t));
```

```bash
node redact.ts
```

```
From customer1@example.com: my table arrived broken. Call me at <phone>.
Ship the replacement to <street-address> instead. Card was <card-number>.
Following up from customer1@example.com about A-10234.
```

The order of the replacements matters: card numbers are replaced before phone numbers, otherwise the phone pattern would eat part of a card number and leave the rest.

The email map lowercases the key, so `MAYA.CHEN@gmail.com` and `maya.chen@gmail.com` get the same placeholder. In a real dataset you'd also rewrite `orders.json` with the same redactor, so the pseudonymous sender still owns the order.

Regular expressions catch formats, not meaning. This redactor leaves names ("Maya" in a signature), apartment numbers, addresses in other formats, and anything written in a screenshot. Treat automatic redaction as a first pass, read the result, and prefer rewriting cases into synthetic ones when the data is sensitive.
