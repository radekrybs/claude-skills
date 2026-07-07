# Decomposition

How to turn a fuzzy, hard task into a sequence of subtasks that can each be
verified. Decomposition is not about making a to-do list — it is about choosing
*where to cut* so that every piece can be checked and the riskiest piece fails
first.

## 1. Start from "done," not from "steps"

Before any breakdown, write acceptance criteria: observable facts that will be
true when the task is finished. Good criteria are checkable by someone who did
not do the work.

**Weak:** "Build the cost estimator."
**Strong:** "Given the sample BOM, the workbook produces a landed-cost total
within the tolerance the user specified, all formula cells recalculate when an
input changes, and the summary tab reconciles to the detail tabs."

If acceptance criteria cannot be written, the task is under-specified. Two
options, in order of preference:

1. Ask — if the ambiguity is material and the user is available.
2. Assume — pick the most probable interpretation, write the assumption down,
   and design the work so the assumption is cheap to swap out later.

## 2. Cut along verification seams

The defining property of a good subtask is that it has a **built-in check**.
Redraw any boundary that produces an uncheckable piece.

| Uncheckable cut | Verifiable re-cut |
|---|---|
| "Write the data layer" | "Data layer loads the three sample files and round-trips them without loss" |
| "Draft the report" | "Outline approved against the acceptance criteria; then each section drafted and self-reviewed against the outline" |
| "Fix the bug" | "Reproduce the bug with a minimal case; then make that case pass; then confirm no adjacent case broke" |
| "Research the market" | "Answer these four specific questions, each with at least two independent sources" |

A useful mental test: *after this subtask, what will I run, open, recompute, or
compare to know it worked?* If the answer is "I'll re-read it," the cut is
wrong.

## 3. Order by risk, not by narrative

Humans naturally plan in narrative order (setup → middle → finish). Models
should plan in **uncertainty order**: the step most likely to invalidate the
plan goes first, even when it feels out of sequence.

High-risk-first candidates:

- Any dependency you have not personally confirmed exists (a library, an API
  shape, a file format, a data field). Spike it with a 5-line proof before
  building on it.
- Any conversion or integration between two systems (data → chart, markdown →
  docx, model → spreadsheet). The seams fail more often than the centers.
- Any assumption inherited from the user's framing ("the CSV has headers,"
  "the API returns JSON"). Look at the actual data before designing around it.
- The subtask you least know how to do. If it is impossible, better to learn in
  minute five than hour three.

A correct plan that fails should fail **cheaply and early**. If your plan's
riskiest step is last, invert it.

## 4. Choose the right granularity

Both extremes fail:

- **Too coarse** — subtasks that take many actions before anything can be
  checked. Defects hide, and when verification finally fails, the search space
  is huge.
- **Too fine** — subtasks smaller than one act-and-check cycle. Overhead
  dominates and the plan becomes noise.

Heuristic: a subtask should be **one loop** — a coherent burst of work followed
by exactly one verification. In code, that is roughly "one behavior plus its
test." In documents, "one section against its outline." In analysis, "one
question answered with sources."

## 5. Separate reversible from irreversible

Classify every step:

- **Reversible** (editing a scratch file, drafting, computing, searching):
  batch freely, iterate fast, be wrong cheaply.
- **Irreversible or costly to reverse** (sending, publishing, deleting,
  overwriting the only copy, spending money, committing to an external
  system): isolate into its own subtask, place it as late as possible, and put
  an explicit checkpoint — usually user confirmation — immediately before it.

Structure work so that the maximum amount of value exists *before* the first
irreversible act.

## 6. The plan is a hypothesis

Write the plan somewhere durable — a todo tool, a `PLAN.md`, or a numbered list
in the response. Then treat it the way a scientist treats a hypothesis:

- Every verification step is also a test of the plan, not just of the work.
- When reality disagrees with the plan, update the plan visibly. Do not
  quietly do something different from what was written — that is how items get
  silently dropped.
- Keep a short "deferred / noticed" list for out-of-scope discoveries. Capture
  them; do not chase them.

## 7. Decomposition patterns by task type

**Build (code, model, tool)**
1. Prove risky dependencies with minimal spikes.
2. Walking skeleton: thinnest end-to-end path that exercises every seam.
3. Flesh out behaviors one loop at a time, verifying each.
4. Hardening pass: edge cases (empty, one, many, malformed, huge).

**Produce (document, deck, spreadsheet)**
1. Confirm format/skill requirements and inspect any input files for real.
2. Outline or schema; check it against acceptance criteria before writing.
3. Generate section by section or tab by tab.
4. Render the actual artifact and inspect it as the reader will see it.

**Investigate (research, debugging, analysis)**
1. Convert the fuzzy question into specific, answerable sub-questions.
2. For each: gather → answer → note confidence and source independence.
3. Actively seek disconfirming evidence for the leading answer.
4. Synthesize with confidence levels attached, not flattened.

**Decide (recommendation, evaluation, comparison)**
1. Fix the criteria and their weights *before* looking at options (prevents
   post-hoc rationalization).
2. Evaluate each option against each criterion with evidence.
3. Stress-test the winner: under what assumption does it lose?
4. Recommend with the load-bearing assumptions stated.
