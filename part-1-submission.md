# Part 1 — Review panel

## 1. Review comments

### Review of Submission A

**[Blocking] `src/App.jsx` (lines 9–19): Catastrophic performance and lifecycle bug**

The `fib(n)` function uses naive recursion. Inside the while loop, this O(2^n) function is invoked twice per iteration (`while (fib(i) < input)` and `var val = fib(i)`). Worse, this logic is wrapped inside a `useEffect` triggered by `[input]` rather than the submit button. This means the sequence recalculates from zero on every single keystroke. Typing a number like "40" will instantly lock the browser's main thread before the user can even press submit.

**[Blocking] `src/App.jsx` (lines 20–25): Unreachable FizzBuzz logic**

The condition order in the if/else block is flawed. Because `if (val % 3 == 0)` is evaluated first, any number divisible by 15 will fall into the 'Fizz' block. The dual condition `else if (val % 3 == 0 && val % 5 == 0)` is completely unreachable, meaning 'FizzBuzz' will never be printed.

**[Blocking] `src/App.jsx` (line 45): Missing input validation**

The text input directly sets the state to `e.target.value` without any filtering. The brief strictly requires that letters and decimals must not appear in the field if typed. This submission fails that core requirement, allowing any string to be passed into the calculation loop.

**[Blocking] `src/App.jsx` (line 17): Incorrect sequence boundary**

The loop condition `while (fib(i) < input)` stops strictly before the input limit. According to Sample 1 in the brief, an input of 13 should include 13 in the output. This code will stop at 8.

**[Should-fix] `src/App.jsx` (line 36): Direct DOM manipulation**

Using `document.getElementById('result').style.display = 'block';` to show the result div bypasses React's rendering lifecycle. The component already has a `submitted` boolean state; this should be used to conditionally render the entire `#result` div, rather than reaching into the DOM directly.

**[Nit] `src/App.jsx` (line 54): Trailing commas**

The rendering map outputs `{item},` for every element. This results in an awkward trailing comma at the end of the sequence. Using `.join(', ')` on the array before rendering, or checking the index against the array length, would produce cleaner output.

---

### Review of Submission B

**[Blocking] `server/fibonacci.js` (lines 6–16): Shared mutable state / cache destruction**

The `sequenceUpTo` function modifies a global `cache.values` array using `.push()` and `.pop()`. If concurrent requests arrive with different limits, or if a user requests a smaller limit after a larger one (e.g. limit 100, then limit 10), the `.pop()` loop destructively mutates the shared cache for all subsequent requests. This is a severe race condition and state bug. The sequence generation should be stateless or use a safe memoization strategy.

**[Should-fix] `server/index.js` (line 9): Missing server-side validation**

The API relies entirely on the frontend's regex to sanitize input. `Number(req.query.limit)` provides no safety if the endpoint is hit directly with negative numbers, strings, or missing parameters. The API contract needs its own defensibility to return a 400 Bad Request for invalid inputs.

**[Should-fix] `src/App.jsx` (lines 22–26): Incomplete fetch error handling**

The try/catch block only catches network failures (like CORS or server down). It does not check `response.ok`. If the API returns a 500 or 400 status code, `data.sequence` will likely be undefined, which will silently break the UI or throw an unhandled exception when attempting to map the array.

**[Should-fix] `tests/fibonacci.test.js` (lines 11–13): Blind spots in test coverage**

The `withFizzBuzz` test manually passes `[1, 2, 3, 5, 8]`. By explicitly omitting 0 from the test array, the test suite misses the modulo zero bug mentioned above. Tests should validate the actual expected edge cases of the sequence.

**[Nit] `src/App.jsx` (line 49): React key uniqueness**

Using ``key={`${index}-${item}`}`` is slightly redundant and can cause rendering blips if the sequence dynamically shifted (though it doesn't here). Using the index alone or a unique ID is generally cleaner for static, non-reorderable lists, but this won't break the current implementation.

---

### Review of Submission C

**[Blocking] `src/lib/fizzbuzz.ts` (lines 10–13): FizzBuzz applied to index, not value**

The `applyFizzBuzz` function evaluates divisibility against the array index rather than the actual numerical value. The brief specifically dictates that if a *value* is divisible by 3 or 5, it should be labelled.

**[Blocking] `src/App.tsx` (line 14) & `src/hooks/useSequence.ts` (lines 13–16): Ignoring the Submit button**

The `handleSubmit` function in the React component is a no-op, and the `useSequence` hook recalculates the sequence automatically via a `useEffect` on every keystroke. This explicitly violates the brief's requirement to show the sequence only when Submit is pressed.

**[Blocking] `server/routes/sequence.ts` (lines 12–16): Dead-end API validation**

The code executes `QuerySchema.safeParse(req.query)` using Zod but completely ignores the result. It proceeds to blindly cast `Number(req.query.limit)` and process the sequence even if the validation failed, rendering the Zod schema entirely useless and leaving the API completely unprotected.

**[Should-fix] `src/App.tsx` (lines 28–32): Incomplete input sanitization**

Relying on `<input type="number" min="0" step="1" />` does not fully satisfy the strict brief requirement that letters and decimals must not appear in the field. Standard browser number inputs still permit typing characters like 'e', 'E', '.', '+' and '-'. The input should be strictly controlled and sanitized via regex on change.

**[Should-fix] `src/hooks/useSequence.ts` (line 15): Orphaned API / architecture mismatch**

The frontend calculates the entire sequence locally by directly importing the domain logic (`applyFizzBuzz(generateSequence(limit))`) into the React hook. While the code generates an Express API for this exact purpose in `server/routes/sequence.ts`, the frontend never makes a network request to use it.

**[Nit] `src/lib/fizzbuzz.ts` (line 10): Hardcoded 15 optimization**

Checking `index % 15 === 0` (ignoring the index vs. value bug for a moment) is a brittle optimization. If the business later adds a rule for 7 (e.g. "Bang"), you are forced to recalculate compound multiples rather than just letting the atomic divisibility rules cascade naturally.

---

## 2. Ranking

### 1. Submission C — hire as Developer II

This candidate demonstrates the strongest engineering fundamentals and architectural maturity. The use of TypeScript, Zod, and pure, testable domain logic shows they understand how to structure modern production applications. However, their execution was incredibly sloppy — they got lost in the tooling and failed to read the brief carefully (applying logic to the index instead of the value, dead-ending their Zod validation, and forgetting to actually call their own API). They have the highest ceiling and the best habits, but they will need coaching on attention to detail and on delivering business value over technical over-engineering.

### 2. Submission B — hire as Developer I

This is a functional, middle-of-the-road submission that achieves the basic requirements with a standard React/Express split. However, the destructive shared mutable cache in the backend demonstrates a critical misunderstanding of server concurrency and state management. This is a fatal flaw for a mid-level engineer, but as a Developer I they have a solid enough foundation in standard patterns to be mentored out of these mistakes.

### 3. Submission A — do not hire

This submission displays a dangerous lack of understanding of fundamental computer science and modern UI frameworks. Putting an O(2^n) recursive calculation inside a `useEffect` that triggers on every keystroke will instantly lock the browser thread. Combined with direct DOM manipulation (`document.getElementById`) inside a React component and fundamentally unreachable basic logic, this candidate would actively harm a production codebase.

---

## 3. Mentoring note

Hi [Candidate Name],

Ahead of our 1:1, I want you to spend some time reviewing the performance implications of the Fibonacci generation in your submission. Specifically, take a close look at how the O(2^n) recursive calculation interacts with the `useEffect` hook triggering on every single keystroke, and consider what that does to the browser's main thread. I also want us to look at the condition ordering in your FizzBuzz if/else block, and how we can leverage React's state rather than direct DOM manipulation to handle the UI changes. Let's walk through how we can refactor this together to align with standard component lifecycles.
