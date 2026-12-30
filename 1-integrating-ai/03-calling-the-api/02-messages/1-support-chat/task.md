importance: 5

---

# A support chat in the terminal

Write `chat.ts`: a command-line chat with Larkspur's support assistant.

- It reads a line from the user, sends it with the full history, and prints the reply.
- It stops when the user types `exit` or an empty line.
- After each reply, it prints the number of input tokens the request used.

Run it, have a five-turn conversation, and watch the input token count. What happens to it, and why?

Use `createInterface` from `node:readline/promises` to read lines:

```ts
import { createInterface } from "node:readline/promises";

const rl = createInterface({ input: process.stdin, output: process.stdout });
const line = await rl.question("you> ");
```
