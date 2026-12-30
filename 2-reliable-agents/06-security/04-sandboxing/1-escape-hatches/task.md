importance: 4

---

# Escape hatches

A teammate wrote two versions of a "run the model's analysis script" tool. Find every problem in each.

Version 1:

```ts
import { exec } from "node:child_process";

function runScript(code: string) {
  return new Promise((resolve) => {
    exec(`node -e "${code}"`, (err, stdout) => resolve(stdout));
  });
}
```

Version 2:

```ts
const args = [
  "run", "--rm", "-i",
  "--network", "host",
  "-v", `${process.env.HOME}:/home/app`,
  "-e", "ANTHROPIC_API_KEY",
  "node:24-alpine", "node", "-",
];
```
