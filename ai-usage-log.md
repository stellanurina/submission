# AI usage log

The brief asks that AI assistance be disclosed along with what it was used for. This is
that disclosure.

**Tools used:** Google Gemini, Claude.

---

## Part 1 — Review panel

- **PR review generation and structuring.** I asked Gemini to write and structure the pull
  request review comments — categorising them into Blocking, Should-fix and Nit — for
  submissions A, B and C, based on the codebase files and screenshots I provided.
- **Instruction interpretation.** I asked Gemini to explain what a PR (pull request) is, how
  to structure review comments, and to translate the technical test instructions and my own
  review notes into plainer language.

## Part 2 — Repair and extend

- **Code refactoring.** I used Gemini and Claude for technical guidance on fixing the defects
  in `submission-b` — in particular rewriting the shared mutable state / cache destruction bug
  in `server/fibonacci.js` — and on how to structure `NOTES.md`.

## Across the exercise

- **Workflow and timeline planning.** I asked for an analysis of my execution speed, workflow
  structure, and a time estimate for completing Part 2.

---

> **Before submitting — check these lines are accurate.**
>
> The list above may understate Part 2. If an assistant produced the working code, the test
> files, `NOTES.md`, `README.md` or the API contract rather than advising on them, say that
> plainly — "drafted the `server/` refactor and the test cases", not "advice on how to fix".
> Also worth listing if true: converting the Part 1 and Part 3 documents to markdown, and
> reviewing the drafts for gaps against the brief. Understating is the one failure mode the
> ground rule is aimed at.
>
> Delete this box before you submit.
