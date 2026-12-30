```ts
const EMAIL = /[\w.+-]+@[\w-]+(\.[\w-]+)+/g;
const CARD = /\b\d(?:[ -]?\d){12,18}\b/g;
const PHONE = /(?:\+1[ .-]?)?\(?\b\d{3}\)?[ .-]?\d{3}[ .-]?\d{4}\b/g;

export function redact(text: string): string {
  return text
    .replace(EMAIL, "[email]")
    .replace(CARD, "[card]")
    .replace(PHONE, "[phone]");
}
```

Test it with a mix of things to redact and things to keep:

```ts
const samples = [
  "Call me at (415) 555-0132 about order A-10234",
  "My number is +1 415.555.0132",
  "Or 415-555-0132, SKU OAK-SIDE-0042, ticket T-5512",
  "Card 4111 1111 1111 1111, email maya.chen@example.com",
  "Refund of $189.00 on 2026-11-03",
];
for (const s of samples) console.log(redact(s));
```

```
Call me at [phone] about order A-10234
My number is [phone]
Or [phone], SKU OAK-SIDE-0042, ticket T-5512
Card [card], email [email]
Refund of $189.00 on 2026-11-03
```

The order of the replacements matters: cards run first, so a 16-digit card number isn't partly matched as a phone number.

The phone pattern needs exactly 3 + 3 + 4 digits, so a date (`2026-11-03` is 4 + 2 + 2) or a five-digit order number doesn't match. Keep a list like `samples` as a unit test: regular expressions for redaction tend to grow, and each change can break a case that used to work.
