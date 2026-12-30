importance: 4

---

# Translate a Python example

You found this in a blog post about rating ticket urgency. Translate it to TypeScript in the style of the course, and make sure it type-checks.

```python
import asyncio
from typing import Literal
from pydantic import BaseModel
from anthropic import AsyncAnthropic

client = AsyncAnthropic(timeout=30.0, max_retries=3)

class Urgency(BaseModel):
    urgency: Literal["high", "normal", "low"]
    reason: str

async def rate(email: str) -> Urgency | None:
    response = await client.messages.parse(
        model="claude-opus-5-6",
        max_tokens=1000,
        system="Rate the urgency of Larkspur Home support emails.",
        messages=[{"role": "user", "content": f"<email>\n{email}\n</email>"}],
        output_format=Urgency,
    )
    return response.parsed_output

async def main():
    emails = [
        "The dresser arrived broken and I move in tomorrow.",
        "Love the new lamp!",
    ]
    results = await asyncio.gather(*[rate(e) for e in emails])
    for email, result in zip(emails, results):
        if result is not None and result.urgency == "high":
            print(f"{email} -> {result.reason}")

asyncio.run(main())
```

Watch out for the units of `timeout`.
