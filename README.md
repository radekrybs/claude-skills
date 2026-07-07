# claude-skills

A collection of [Claude Code skills](https://code.claude.com/docs/en/skills) — reusable operating procedures that Claude loads on demand to handle specific kinds of tasks well.

## Skills

### [`hard-task-execution`](./hard-task-execution)

An operating procedure for tackling hard tasks: multi-step, ambiguous, high-stakes, or open-ended work where a wrong intermediate step can silently corrupt the final result (code builds/refactors, financial models, legal drafts, long research, agentic pipelines, document generation, etc.).

It boils down to one control loop:

```
UNDERSTAND  →  PLAN  →  ACT (one subtask)  →  VERIFY  →  ORIENT  →  (repeat / re-plan / ask / stop)
```

Built around three pillars, each with its own reference doc:

1. **Decompose** ([`references/decomposition.md`](./hard-task-execution/references/decomposition.md)) — cut a fuzzy goal into subtasks along *verification seams* (each subtask must be independently checkable), order them by risk rather than narrative convenience, and separate reversible work from irreversible actions that need a checkpoint.
2. **Verify** ([`references/verification.md`](./hard-task-execution/references/verification.md)) — check work using a mechanism *different* from the one that produced it: execute code instead of re-reading it, render documents instead of trusting the generator, recompute numbers via an independent route, adversarially re-read prose.
3. **Decide** ([`references/deciding-next.md`](./hard-task-execution/references/deciding-next.md)) — after each verification, pick exactly one move: continue, re-plan, ask the user, or stop — with explicit triggers for each and a "three-strikes" rule to escape rabbit holes.

A fourth doc, [`references/failure-modes.md`](./hard-task-execution/references/failure-modes.md), is a crib sheet of 14 known failure modes (confident fabrication, happy-path bias, symptom-patching death spirals, silent item drops, verification theater, etc.) each paired with its guardrail — worth a skim at the start of any long task.

#### When it kicks in

Claude loads this skill automatically when a task looks hard: multi-step, ambiguous, high-stakes, likely to need more than a handful of tool calls, or already going badly (repeated failures, drifting scope, uncertainty about whether the work is actually done).

#### Installing it

Drop the `hard-task-execution/` directory into your skills path, e.g.:

```bash
# Project-level (this repo's skills apply only to that project)
cp -r hard-task-execution /path/to/your/project/.claude/skills/

# User-level (available across all your projects)
cp -r hard-task-execution ~/.claude/skills/
```

Claude Code picks up any `SKILL.md` under a configured skills directory automatically — no further setup needed. See the [skills documentation](https://code.claude.com/docs/en/skills) for details on how skill discovery and loading works.

## License

MIT — see [LICENSE](./LICENSE).
