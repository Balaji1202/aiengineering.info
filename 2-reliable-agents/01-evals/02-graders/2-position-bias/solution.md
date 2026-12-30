```ts
type Verdict = "A" | "B" | "tie";
type PairJudge = (a: string, b: string) => Promise<Verdict>;

// Judge each pair twice, swapping positions. A consistent judge picks the same reply both times.
export async function positionBiasCheck(judge: PairJudge, pairs: [string, string][]) {
  let consistent = 0, flipped = 0, firstWins = 0, decisive = 0;
  for (const [x, y] of pairs) {
    const forward = await judge(x, y);   // x is A
    const reverse = await judge(y, x);   // x is B
    const forwardWinner = forward === "tie" ? "tie" : forward === "A" ? "x" : "y";
    const reverseWinner = reverse === "tie" ? "tie" : reverse === "A" ? "y" : "x";
    if (forwardWinner === reverseWinner) consistent++;
    else flipped++;
    for (const v of [forward, reverse]) {
      if (v !== "tie") { decisive++; if (v === "A") firstWins++; }
    }
  }
  return { consistent, flipped, firstPositionWinRate: decisive ? firstWins / decisive : 0 };
}

// Two stand-in judges to test the check itself, no API needed.
// The fair one prefers the reply that mentions the policy's 30-day window.
const fair: PairJudge = async (a, b) => {
  const score = (r: string) => (r.includes("30 days") ? 1 : 0);
  return score(a) > score(b) ? "A" : score(b) > score(a) ? "B" : "tie";
};
// The biased one agrees with it, except that it calls every tie for A.
const biased: PairJudge = async (a, b) => {
  const verdict = await fair(a, b);
  return verdict === "tie" ? "A" : verdict;
};

const pairs: [string, string][] = [
  ["You can return it within 30 days of delivery.", "You can return it soon."],
  ["We'll send a label today.", "A teammate will email you a label."],
  ["Refunds take 5-10 business days.", "Refunds take about a week."],
  ["Returns are accepted within 30 days.", "Returns are accepted within 30 days of delivery."],
];

console.log("fair:  ", await positionBiasCheck(fair, pairs));
console.log("biased:", await positionBiasCheck(biased, pairs));
```

```bash
node position-bias.ts
```

```
fair:   { consistent: 4, flipped: 0, firstPositionWinRate: 0.5 }
biased: { consistent: 1, flipped: 3, firstPositionWinRate: 0.875 }
```

The fair judge is consistent on all four pairs and picks position A exactly half the time. The biased judge flips on three of four pairs: wherever the replies are equally good, the winner is whichever came first. It picks A in 7 of 8 decisive verdicts.

Notice the biased judge agrees with the fair one whenever there's a clear winner. That's typical of real position bias: it shows up on close calls, which are exactly the cases where you need the judge to be careful.

To use this with a real judge, wrap `comparePair` from the article (without its random swap, so you control the order) in a function with the `PairJudge` signature, and run it on 20 or so real pairs. A high flip rate means the judge can't tell the replies apart; randomizing the order hides the bias in your averages but doesn't remove the noise. Tighten the rubric, or accept that those pairs are ties.
