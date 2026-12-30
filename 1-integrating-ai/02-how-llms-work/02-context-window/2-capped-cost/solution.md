```ts
const SYSTEM = 1000;
const USER_TURN = 300;
const REPLY = 200;
const KEEP_TURNS = 4;

let totalInput = 0;

for (let turn = 1; turn <= 20; turn++) {
  const previousTurns = Math.min(turn - 1, KEEP_TURNS);
  const input = SYSTEM + previousTurns * (USER_TURN + REPLY) + USER_TURN;
  totalInput += input;
}

console.log(totalInput);   // 61000
```

Capping the history halves the total, and more importantly, the cost per turn stops growing: from turn 5 on, every request is 3,300 tokens, so a 100-turn chat costs about five times as much as a 20-turn one. With the full history it would cost over twenty times as much.

The price is the problem from the previous task: whatever was said more than four turns ago is gone unless you keep it somewhere else. Real systems combine a cap like this with a summary or task state.
