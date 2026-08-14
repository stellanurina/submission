# Part 2 — Notes

## Fixed, and why

**`0` was labelled `FizzBuzz`.** Zero is divisible by everything, and the brief's
samples print `0`. Root cause: the divisibility test was written without
considering zero. Now handled once in `labelFor` (`server/labels.js`), so the
rule holds for any divisor added later.

**The shared cache — worse than I wrote in my review.** `sequenceUpTo` popped a
module-level array to size and returned it by reference. I flagged the
smaller-limit-after-larger case; running it showed that `?limit=0` truncates the
cache to `[0]`, after which every request returns `[0, NaN]` until restart, and
`?limit=-1` empties it entirely. One request permanently breaks the endpoint for
everyone. Root cause: an unmeasured optimisation holding state across requests.
Only 79 Fibonacci values fit below `Number.MAX_SAFE_INTEGER`, so I removed the
cache rather than making it safe. `sequenceUpTo` is now pure and throws on input
it cannot answer exactly.

**API contract (2.3).** `Number()` is not a validator — it accepts `" 12 "`,
`"1e3"`, `"0x10"`, `"-4"`, and turns a missing parameter into `0`. Digits-only
validation in `server/limit.js`; `400` with `{ error: { code, message, field } }`.
Full contract in the README.

**Client (2.4 prerequisite).** `fetch` resolves on 4xx, so a `400` left
`data.sequence` undefined. `App.jsx` now checks `response.ok`.

## Labelling rule (2.4)

Rules live in `server/config/labels.json`. **Every matching rule contributes its
label, concatenated in ascending divisor order.** Today: 15 → `FizzBuzz`,
21 → `Fizz`, 105 → `FizzBuzz`. With `7 → Bang` added: 15 → `FizzBuzz`,
21 → `FizzBang`, 105 → `FizzBuzzBang`. It reproduces current behaviour without a
third hard-coded case, and adding a rule can never silently change a value that
already matched — unlike first-match-wins. Sorting at load means file order
doesn't matter. Bad config stops the server at startup.

## Deliberately not done

- No `supertest`, so no HTTP-level tests. Validation is a tested pure function and
  `app.js` exports a factory, so they are half an hour away, not a redesign.
- No BigInt: past `MAX_SAFE_INTEGER` the arithmetic stops being exact, so the API
  rejects rather than lies. That is a product decision.
- No auth, rate limiting or UI rework — the defects were on the server, and the
  payload is 79 items at most.

## Next, for production

CI running the suite on every PR; HTTP contract tests; config validated in CI and
reloadable without a restart; request logging with an alert on 400 rate.

## Two things in the brief

The input is specified as a **whole positive number**, but every sample starts at
`0`. I accept `0`. Taken literally, "divisible by 3 prints Fizz" also makes `0`
print `FizzBuzz`, contradicting all three samples — I treated the samples as
authoritative and made "0 is never labelled" explicit.

## AI assistance

*(Replace with what you actually did.)* I used Claude for Part 2: discussing the
root cause of the cache defect, drafting the `server/` refactor, the tests and
this file. I confirmed the `[0, NaN]` behaviour against the original myself,
which is what moved that defect up my list. The Part 1 review, the decisions
about what to fix and leave, and the labelling rule are mine.
