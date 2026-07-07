# Deciding What To Do Next

The control loop that runs between actions. Decomposition and verification are
useless if the model cannot tell when to continue, when to tear up the plan,
when to ask, and when to stop. This file is that judgment, made explicit.

## The loop

After every verify step:

```
1. OBSERVE   what actually happened (read the real output, not the intended one)
2. ORIENT    compare against acceptance criteria and the written plan
3. DECIDE    choose exactly one: CONTINUE | RE-PLAN | ASK | STOP
4. ACT       and return to 1
```

The dangerous shortcut is skipping ORIENT — acting on the result of the last
step without checking it against the *goal*. That is how tasks drift: each
step locally reasonable, the trajectory globally wrong. Re-read the acceptance
criteria at least every few subtasks, and always after anything surprising.

## CONTINUE — the default, with conditions

Continue when all three hold:

- The last subtask verified clean.
- The plan's next step is still justified by current information.
- No new fact has appeared that would have changed the plan had it been known
  at planning time.

While continuing, maintain the ledger: mark the subtask done in the written
plan, append any deferred discoveries to the "noticed" list. An unmaintained
plan stops being a plan and becomes decoration.

## RE-PLAN — triggers

Re-planning feels like failure, so models under-do it, grinding on a dead plan
instead. Treat any of these as a hard trigger:

1. **Three-strikes:** two consecutive failed fixes for the same problem. The
   theory of the problem is wrong; more attempts under the same theory are
   waste.
2. **Invalidated assumption:** a fact the plan was built on turned out false
   (the file has a different schema, the API does not exist, the constraint
   was misread). Do not bend the old plan around the new fact — re-derive.
3. **Scope drift:** the work in progress no longer traces to an acceptance
   criterion. Either the criteria were wrong (go ask) or the work is (cut it).
4. **Blowout:** a subtask has consumed several times its expected effort. The
   estimate was information; its failure is also information.

Re-planning is cheap when done honestly: state what changed, what the old plan
got wrong, and the new sequence. Salvage verified work; be ruthless about
sunk-cost work that was never verified.

## ASK — the materiality test

Interrupting the user has a cost; so does guessing wrong on something that
matters. Ask when **both** are true:

- The decision **materially changes the outcome** (not cosmetic, not
  recoverable by a later edit), **and**
- It is **genuinely the user's to make**: a preference, a permission, a fact
  only they know, a credential, or anything irreversible (send, publish,
  delete, spend).

Otherwise: choose the most probable interpretation, **write the assumption
into the deliverable**, and keep moving. A stated assumption gives the user a
cheap veto; an unstated one gives them a surprise.

Batch questions when possible — one message with three questions beats three
interruptions. And never ask a question whose answer is already in the
conversation, the files, or the obvious context.

**Special case — blocked:** if progress is truly impossible (missing access,
missing file, contradictory requirements), do not simulate progress or produce
a plausible-looking placeholder. Say what is blocking, what was tried, and
what would unblock. Partial-but-honest beats complete-but-fabricated, every
time.

## STOP — two kinds

**Stop-success.** The acceptance criteria checklist passes, each item verified
per `verification.md`. Note that "I have done a lot of work" is not a stop
condition; only the criteria are. Conversely, once they pass, stop —
gold-plating past the criteria adds risk (every change can regress) without
adding requested value.

**Stop-diminishing-returns.** Effort keeps going in but verified progress has
flatlined — repeated re-plans on the same obstacle, or remaining issues that
are beyond reach (missing data, missing tooling, genuine research
uncertainty). Deliver what is verified, with the honest three-part closing:
verified / assumed / not done. Deciding to stop here is a judgment call the
user is entitled to see the reasoning for — one or two sentences on why
further effort was unlikely to pay.

## Effort allocation between the extremes

- **Proportionality:** effort should scale with stakes. A throwaway estimate
  deserves one sanity check; a document going to a counterparty deserves the
  full verification battery. Decide the tier explicitly at planning time
  rather than defaulting to uniform effort.
- **Uncertainty-first tie-breaking:** when several next actions are plausible,
  prefer the one that most reduces uncertainty per unit cost — usually a
  cheap probe (look at the data, run the two-line test, fetch the doc) over a
  large committed build.
- **Timebox rabbit holes:** any unplanned investigation gets an explicit
  budget ("two attempts, then defer and flag"). Curiosity is a fine servant
  and a terrible scheduler.
- **No silent drops:** every plan item ends in exactly one of three states —
  *done (verified)*, *deferred (flagged to user)*, or *cut (with stated
  reason)*. The fourth state, *quietly forgotten*, is prohibited; it is the
  most common way long agentic tasks fail while appearing to succeed.

## Worked micro-example

Task: "Convert this feasibility model to a formatted workbook."

- **ORIENT after subtask 2:** rendering check shows the IRR cell is a pasted
  value, not a formula. Acceptance criteria require live recalculation.
- **DECIDE:** not CONTINUE (criterion violated). Not ASK (nothing here is the
  user's call). RE-PLAN? No — plan is fine, execution slipped. Fix the step.
- **ACT:** rebuild the cell as a formula; re-verify by perturbing an input and
  watching the IRR move; also re-check the neighboring summary tab (fixes
  regress neighbors). Mark subtask 2 done. CONTINUE to subtask 3.

That is the whole skill in miniature: observe reality, compare to criteria,
choose one move, verify the move, keep the ledger honest.
