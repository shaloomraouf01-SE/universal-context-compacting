# Universal Context Compacting

Preserve reliable task context across long conversations and agent runs.

A good compact summary lets a new agent resume the work in 2 minutes without re-reading the whole conversation. A bad one looks short but loses the goal, a constraint, or the next step.

## What this skill does

- Keeps the goal, requirements, constraints, decisions, and next action intact while removing repetition and irrelevant branches
- Separates **confirmed facts**, **inferences**, **unknowns**, and **conflicts** — never turning an assumption into a fact
- Preserves provenance (user statement, file/source, tool result, or inference) so claims can be traced back to evidence
- Gives a safe resumption protocol: treat a summary as fallible and stale, verify consequential details against the source

## When to use it

- Before context limits are likely to be reached (over 15,000 tokens, or over 60% of the context window)
- Before handing work to another agent or session
- At meaningful milestones in a long-running task
- When resuming work from a saved summary
- When the user asks to remember, summarize, or continue prior work

Do not compact merely for its own sake when the active context is short and clear (under 5,000 tokens).

## Compaction levels

| Level | Use when | Target length |
|---|---|---|
| **Short** | Simple task, 1 goal, few decisions | 150–250 words |
| **Medium** | Normal multi-step task | 400–600 words |
| **Detailed** | Complex / high-stakes task | 800–1,200 words |

Default to **Medium**. Aim for 60–80% token reduction.

## Never-Drop List

Even in the Short level, never drop: the goal and expected deliverable, deadlines and dates, exact identifiers (names, IDs, URLs, file paths), pending work and next action, blockers, approval requirements, safety and privacy constraints, user preferences that change the work, and decisions already made.

## Files

- `SKILL.md` — the full skill, v2.0

## Evaluation

Test on 10 representative tasks. Pass targets: 0 lost requirements, 0 assumptions promoted to facts, 90%+ task completion after resumption, 1 or fewer unnecessary clarifications per task, and 60–80% token reduction.

## Version

- **v2.0 (2026-12-06):** Added triggers, compaction levels, Never-Drop List, Bad vs Good example, conflict-resolution priority order, Muse-specific integration, and measurable evaluation targets.
- **v1.0:** Original skill — core rules, summary format, resumption protocol, and quality check.
