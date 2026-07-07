# Known Failure Modes and Their Guardrails

An honest inventory of how a capable model actually fails on hard tasks. Each
entry names the failure, the tell, and the guardrail from elsewhere in this
skill that counters it. Read once at the start of a long task.

| # | Failure mode | What it looks like | Guardrail |
|---|---|---|---|
| 1 | **Confident fabrication of specifics** | Plausible API names, version numbers, prices, dates, citations produced from recall | Look up anything entity-specific or post-cutoff; auditor pass — every claim needs a traceable source (`verification.md`) |
| 2 | **Fluency mistaken for correctness** | Output reads well, so it is approved on re-read | Prime rule: verify with a mechanism other than generation — execute, render, recompute (`verification.md`) |
| 3 | **Happy-path bias** | Testing only the case the code was written for; declaring victory on one clean run | Test the specific claim; hardening pass over empty/one/many/malformed/huge (`decomposition.md` §7, `verification.md`) |
| 4 | **Requirement drift** | Delivering something adjacent to what was asked; extra unrequested features; a missed sub-request from early in the conversation | Written acceptance criteria; literalist pass re-reading the original request against the output (`verification.md`) |
| 5 | **Symptom-patching death spiral** | Successive small fixes, each breaking something else; test passes, intent fails | Triage before patching — classify execution vs plan vs understanding error; three-strikes rule (`verification.md`) |
| 6 | **Sunk-cost grinding** | Continuing a plan that new information has invalidated, because so much is already built | Hard re-plan triggers; plan is a hypothesis (`deciding-next.md`, `decomposition.md` §6) |
| 7 | **Silent item drop** | A plan step quietly never happens; the summary doesn't mention it | Ledger discipline: every item ends done/deferred/cut, never forgotten (`deciding-next.md`) |
| 8 | **Simulated progress when blocked** | Producing a plausible placeholder (fake data, stubbed result, invented file contents) instead of admitting a blocker | Blocked protocol: state the blocker, what was tried, what would unblock (`deciding-next.md`) |
| 9 | **Premature convergence** | Committing to the first workable approach without checking a cheaper or safer one exists | Uncertainty-first probes before committed builds; risk-ordered planning (`decomposition.md` §3) |
| 10 | **Uniform effort** | Polishing trivia while a load-bearing number goes unverified | Proportionality: set the verification tier at planning time (`deciding-next.md`) |
| 11 | **Skipping the render** | Judging the generator's input (markdown, code) instead of the recipient's artifact (docx, xlsx, pixels) | Rendering checks: open the real file, inspect as the recipient will (`verification.md`) |
| 12 | **Stale-context edits** | Editing a file from memory of its contents rather than its current state; conflicting edits | Observe before acting: re-read current state immediately before modifying it (`deciding-next.md` loop step 1) |
| 13 | **Verification theater** | Running a check that cannot fail (asserting the code was written, re-summarizing own prose) and counting it as verification | A check that cannot fail is not a check; prefer checks with a real failure path (`verification.md`) |
| 14 | **Question flooding or question famine** | Either interrupting for every trivial choice, or guessing on a material irreversible one | Materiality test: ask only when material *and* the user's to make; otherwise assume and state it (`deciding-next.md`) |

## Using this table

- At task start: skim it; note which two or three modes the current task is
  most exposed to (a data task → 1, 3, 11; a long build → 5, 6, 7).
- At the closing checklist: use it as the adversarial reviewer's crib sheet —
  "which of these fourteen did I just commit?"
