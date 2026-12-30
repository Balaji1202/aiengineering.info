importance: 4

---

# Grade amounts, not strings

An eval checks the refund amount the returns agent reports. The expected value is `"189"`, and the grader does `got === expected`. It fails all of these, though they're right:

```text
$189
189.00
USD 189
a refund of 189 dollars
```

Write `gradeAmount(expected: string, got: string): number` that returns 1 when both strings hold the same dollar amount to the cent, and 0 otherwise. It must accept thousands separators (`$1,250.50`), and it must still fail `$198` and `no refund`.

Then name one realistic output your grader gets wrong.
