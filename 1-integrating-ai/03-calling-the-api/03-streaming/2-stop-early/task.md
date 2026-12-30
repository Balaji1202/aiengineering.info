importance: 3

---

# Stop when you have enough

Larkspur's product editor shows a short preview of a generated description while the writer decides whether to keep it.

Write `preview.ts` that streams a detailed description of a solid oak dining table, prints the text as it arrives, and **stops the request** once 300 characters have arrived. At the end, print either `[complete: <stop_reason>]` if the model finished first, or `[preview stopped after N characters]` if you stopped it.

Hint: `MessageStream` has an `abort()` method. Find out what `finalMessage()` does after an abort.
