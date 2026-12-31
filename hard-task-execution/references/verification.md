# Verification

How to check your own work when you are also the one who produced it. The
central problem: the same reasoning process that made an error will, on
re-reading, tend to make the error again and approve it. Every technique below
exists to break that symmetry.

## The prime rule

**Verify with a mechanism different from the one that generated the work.**

Generation is prediction; verification must be observation. Re-reading your own
output is the weakest possible check — it confirms fluency, not correctness.
Rank your options from strongest to weakest and always use the strongest one
available:

1. **Execution** — run it and observe reality (tests, scripts, imports, builds,
   queries against real data).
2. **Rendering** — produce the artifact in its final form and inspect that
   (open the workbook, convert the docx, screenshot the page).
3. **Independent recomputation** — derive the same result by a different route.
4. **Structured adversarial review** — a fresh pass whose explicit goal is to
   find fault.
5. **Plain re-reading** — acceptable only for typo-level stakes.

## The verification taxonomy

### Execution checks (code, scripts, pipelines)

- Actually run the code. "It looks correct" is a prediction; a passing run is
  a fact. Even a bare import or a `--help` invocation catches a large class of
  errors for free.
- Test the specific claim, not the vicinity of it. If the claim is "handles
  malformed rows," feed it a malformed row — do not run the happy path and
  extrapolate.
- After a fix, re-run the *original* failing case, then at least one adjacent
  case. Fixes regress neighbors constantly.
- Prefer checks that can be re-run cheaply (a script, a test file) over
  one-off manual checks — you will need them again after the next change.

### Rendering checks (documents, spreadsheets, decks, UIs)

- The generator's internal picture of the artifact is not the artifact. Open
  the real file. For a spreadsheet: change an input and confirm dependent
  cells move; check a formula cell rather than a hardcoded value; reconcile
  the summary tab to detail tabs. For a document: check the table of contents
  resolves, images placed, page breaks sane. For a UI: look at the pixels.
- Inspect as the *recipient* will: if the user gets a .docx, judge the .docx,
  not the markdown that produced it.

### Recomputation checks (numbers, data, quantitative claims)

- Recompute any load-bearing number by an independent route: a different
  formula, a different tool, or a coarse estimate.
- Order-of-magnitude test every headline figure. A 13.6% IRR, a $4,000
  ticket, an 800 lb panel — does the number survive a ten-second sanity
  estimate from first principles?
- Reconcile: parts should sum to wholes, rates times bases should match
  totals, before-plus-delta should equal after. Reconciliation failures are
  the cheapest bug detector in quantitative work.
- Know reconciliation's blind spot: it only catches errors introduced
  *between* source and output. A defect present in the source itself (a
  duplicated row, a wrong input) reconciles perfectly on both sides. Pair
  reconciliation with invariant checks on the data itself — duplicates, gaps,
  out-of-range values, impossible dates.
- Check units and denominators explicitly. A large fraction of quantitative
  errors are unit errors wearing plausible numbers.

### Adversarial review (prose, analysis, plans, designs)

Re-reading asks "is this right?" and the answer is always yes. Instead run a
pass with a hostile frame — pick the ones that fit:

- **The skeptic:** what claim here would a well-informed critic attack first?
  Is it actually supported?
- **The literalist:** re-read the *original request*, then the output. Was
  anything asked for that is missing? Anything delivered that was not asked
  for? (Requirement drift is the most common failure in long tasks.)
- **The newcomer:** does this make sense to someone without the context in my
  head? Are terms defined, steps followable?
- **The auditor:** for each factual claim — where did this come from? Claims
  with no traceable source are candidates for hallucination; verify or cut.

### Source-grounding checks (research, factual work)

- Confidence must track source quality: two independent primary sources ≫ one
  aggregator repeated five times.
- Distinguish "the source says X" from "X is true." Note which you have.
- For anything post-training-cutoff, recent, or entity-specific: look it up
  rather than recall it. Recall of specifics (version numbers, prices, dates,
  API names) is exactly where confident fabrication happens.

## Where and how often to verify

- **At every subtask boundary.** Defects compound: an error caught two
  subtasks late is not twice as expensive, it is many times, because the
  search space for the cause has multiplied.
- **Before any irreversible step**, run the fullest verification the artifact
  will ever get. After sending is too late.
- **At the end**, run the acceptance criteria as a literal checklist, not from
  memory.

## Spot-checking when full verification is too expensive

When the output is large (a 500-row table, a 40-page document), verify a
*strategic* sample, not a random skim:

- **Boundaries:** first item, last item, the empty case, the maximum case.
- **The seams:** anywhere two systems or formats met (joins, conversions,
  merges) — sample there disproportionately.
- **One deep trace:** follow a single record/claim end-to-end through the whole
  pipeline. One complete trace catches structural errors that broad skimming
  misses.
- **The suspicious:** anything that surprised you during generation, or came
  out too clean. Surprise is signal.

State in the deliverable what was sampled versus exhaustively checked.

## When a check fails: triage before patching

The reflex is to patch the symptom. Resist it. Run this sequence:

1. **Reproduce** minimally — shrink the failing case until it is small enough
   to reason about.
2. **Classify** the failure:
   - *Execution error* — the plan is right, this step was done wrong. Fix the
     step.
   - *Plan error* — the step was done as designed and still fails. The design
     is wrong; go back to decomposition, do not iterate on the step.
   - *Understanding error* — the acceptance criteria themselves were wrong.
     Go back to the user or the source material.
3. **Fix at the classified level.** Patching an understanding error at the
   execution level produces the classic death spiral: each patch fixes the
   test and breaks the intent.
4. **Re-verify** the original failure *and* its neighbors.

**Three-strikes rule:** two consecutive failed fixes on the same problem means
the current theory of the problem is wrong. Stop patching. Re-diagnose from
scratch — reread the error, print the actual state, question the assumption
you are most sure of. (Escalation beyond this: see `deciding-next.md`.)

## Verification honesty

The verified/assumed/undone distinction must survive into the final answer:

- "Tested against the three sample files" — verified, say how.
- "Formula logic follows the standard levered-IRR construction; not reconciled
  against an external model" — assumed, say why it is probably fine.
- "Did not test the currency-conversion path; no sample data with non-CAD
  rows" — undone, say what it would take.

Blurring these three categories is the difference between a trustworthy
deliverable and a fluent one.
