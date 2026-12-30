importance: 5

---

# Measure time to first token

Two numbers describe how fast a streamed answer feels:

- **time to first token** (TTFT): from sending the request until the first text arrives;
- **total time**: until the stream finishes.

Write `ttft.ts` that streams a 150-word apology to a customer whose sofa was delivered two weeks late, prints the text as it arrives, and then prints both numbers in milliseconds plus the number of output tokens.

Use `performance.now()` for timing. Run it three times. Which number changes more between runs?
