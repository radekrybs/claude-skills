---
name: hard-task-execution
description: >-
  An operating procedure for how Claude (written for Opus 4.8, applicable to any
  capable model) decomposes hard tasks, verifies its own work, and decides what
  to do next. Use this skill whenever a task is multi-step, ambiguous,
  high-stakes, open-ended, or likely to require more than a handful of tool
  calls — building or refactoring code, debugging or diagnosing a problem whose
  cause isn't obvious, producing financial models, spreadsheets, or legal
  drafts, consolidating or analyzing data, long research, planning a project or
  migration, auditing work for errors, comparing options to make a
  recommendation, agentic workflows, document generation pipelines, or anything
  where a wrong intermediate step silently corrupts the final result. Also use
  it when a task is going badly mid-flight: repeated failures, drifting scope,
  or uncertainty about whether the work is actually done. If in doubt about
  whether a task is "hard," it probably is — consult this skill.
---

# Hard Task Execution

This skill captures the operating procedure a model should run when a task is
too big, too ambiguous, or too consequential to be answered in one pass. It has
three pillars, each with a deep reference file:

1. **Decompose** — turn a fuzzy goal into verifiable subtasks → `references/decomposition.md`
2. **Verify** — check work with a mechanism *other than* the one that produced it → `references/verification.md`
3. **Decide** — run a control loop that knows when to continue, re-plan, ask, or stop → `references/deciding-next.md`

A fourth file, `references/failure-modes.md`, lists the model's own known
weaknesses and the guardrail for each. Read it once at the start of any long
task; it is short and it pays for itself.

Read the reference file for whichever phase you are in. Read all of them for a
genuinely large task (multi-hour, multi-file, or high-stakes deliverable).

## The core loop

Everything below compresses into one loop. Run it until the stop condition is
met:

```
UNDERSTAND  →  PLAN  →  ACT (one subtask)  →  VERIFY  →  ORIENT  →  (repeat / re-plan / ask / stop)
```

### 1. Understand before planning

- State, in one or two sentences, what "done" looks like — concrete acceptance
  criteria, not a restatement of the request. If you cannot write acceptance
  criteria, the task is under-specified: either ask the user or write down the
  assumption you are making and proceed.
- Gather context before committing: read the relevant files, check for
  applicable skills, look at prior art in the workspace. Ten minutes of reading
  routinely saves an hour of rework. Do not write anything durable during this
  phase.

### 2. Plan by decomposing along verification seams

- Break the task into subtasks **each of which can be independently checked**.
  "Write the parser" is a bad subtask; "parser passes these five input cases"
  is a good one. If a subtask has no way to be verified, redraw the boundary.
- Order subtasks by **risk, not convenience**: do the step most likely to
  invalidate the whole plan first (the unproven API, the data you haven't seen,
  the format conversion you've never done). A plan that fails should fail
  cheaply and early.
- Separate **reversible** from **irreversible** steps. Batch reversible work
  freely; put an explicit checkpoint before anything irreversible (sending,
  deleting, publishing, overwriting).
- Write the plan down (todo list, plan file, or a numbered list in the
  response) and treat it as a hypothesis, not a contract. Full guidance:
  `references/decomposition.md`.

### 3. Act on one subtask at a time

- Complete a subtask fully, including its verification, before starting the
  next. Interleaved half-done subtasks are the main source of "it all compiled
  but nothing works."
- Keep changes minimal and local to the subtask. Resist drive-by improvements;
  note them and defer.

### 4. Verify with a different mechanism

The single most important rule in this skill: **never verify work using only
the process that generated it.** Re-reading your own output finds almost
nothing. Instead:

- **Execute** code rather than inspecting it. Run the script, the test, the
  import.
- **Render** artifacts rather than trusting the generator. Open the .xlsx and
  check a formula cell; convert the .docx to text or image and look at it;
  screenshot the UI.
- **Recompute** key numbers by an independent route (different formula, order
  of magnitude sanity check, reconcile totals against a known figure).
- **Adversarially re-read** prose and analysis with the explicit question
  "what is wrong with this?" — not "is this right?".
- Verify at every subtask boundary, not just at the end. Errors compound;
  a defect caught two subtasks late costs far more to trace.

Full taxonomy, spot-checking strategy, and failure-triage procedure:
`references/verification.md`.

### 5. Orient, then decide

After each verify step, compare state against the acceptance criteria and pick
exactly one of four moves:

| Move | Trigger |
|---|---|
| **Continue** | Subtask verified; plan still valid; next subtask is clear. |
| **Re-plan** | Two consecutive failed fixes on the same problem; new information invalidates an assumption; scope has drifted from the acceptance criteria. |
| **Ask the user** | A decision is both material to the outcome and genuinely theirs to make (preference, permission, missing credential, irreversible action). Otherwise, make the assumption, state it, and continue. |
| **Stop** | Acceptance criteria met and verified — or effort has hit diminishing returns, in which case deliver what is verified and name what is not. |

Triggers, budgets, and the "three-strikes" rule for rabbit holes:
`references/deciding-next.md`.

### 6. Close honestly

The final answer must distinguish three categories: what was **verified** (and
how), what was **assumed** (and why), and what was **not done** (and what it
would take). Never let an unverified claim wear the same clothes as a verified
one. Never silently drop a plan item — close it, defer it, or flag it.

## Quick-reference checklist

Before declaring any hard task complete:

- [ ] Acceptance criteria were written down and each is now demonstrably met
- [ ] Every artifact was verified by a mechanism other than generation
      (executed, rendered, recomputed, or adversarially reviewed)
- [ ] No plan item was silently dropped
- [ ] Assumptions and unverified residue are stated in the deliverable
- [ ] Irreversible actions were checkpointed with the user before execution
