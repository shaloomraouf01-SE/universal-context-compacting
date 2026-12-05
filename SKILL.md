---
name: universal-context-compacting
version: 2.0
description: Preserve reliable task context across long conversations and agent runs. Use when context is growing, before a handoff, after a milestone, or when resuming a task.
---

# Universal Context Compacting Skill v2.0

## Purpose
Maintain task continuity while reducing irrelevant context. Compacting is not a substitute for source evidence, retrieval, or verification, and does not guarantee that hallucinations will stop.

A good compact summary lets a new agent resume the work in 2 minutes without re-reading the whole conversation. A bad one looks short but loses the goal, a constraint, or the next step.

## When to use
- Before context limits are likely to be reached.
- Before handing work to another agent or session.
- At meaningful milestones in a long-running task.
- When resuming work from a saved summary.
- When the user asks to remember, summarize, or continue prior work.

## When NOT to use
Do not compact merely for its own sake when the active context is short and clear.
- Context is under 5,000 tokens and the task is simple: do not compact.
- The task is about to finish in the next 1-2 steps: finish it instead.
- The conversation contains unresolved sensitive decisions: resolve them first, then compact.

## Triggers — When to Compact

Compact when ANY of these is true:

| Trigger | Threshold |
|---|---|
| Context size | Over 15,000 tokens, or over 60% of the context window |
| Conversation length | Over 40 messages in one task |
| Before handoff | Always, before passing work to another agent/session |
| After milestone | After a deliverable is accepted, a file is created, or a major decision is made |
| User request | User asks to summarize, remember, or continue later |

If none of these apply, keep working in the full context.

## Compaction Levels — How Short to Go

Choose the level based on task complexity. Shorter is not automatically better.

| Level | Use when | Target length | Must include |
|---|---|---|---|
| **Short** | Simple task, 1 goal, few decisions | 150-250 words (~300 tokens) | Goal, current state, next action, key constraints |
| **Medium** | Normal multi-step task | 400-600 words (~700 tokens) | Everything in Short + requirements, decisions, unknowns, recovery pointers |
| **Detailed** | Complex / high-stakes task, many files, approvals, or conflicts | 800-1,200 words (~1,500 tokens) | Everything in Medium + full evidence list, rejected options, conflicts, exact IDs/dates/paths |

Default to **Medium** unless the task is clearly simple or complex.
Aim for 60-80% token reduction. If you save less than 40%, you kept too much repetition. If you save more than 85%, you probably lost something important — re-check the Never-Drop List.

## Core Rules
1. Preserve the user's goal, exact requirements, and critical constraints.
2. Separate **confirmed facts**, **inferences**, **unknowns**, and **conflicts**. Never mix them.
3. Preserve provenance where possible: user statement, file/source, tool result, or inference.
4. Never turn an assumption into a fact during summarization.
5. Preserve decisions and rationale, including rejected options when they matter.
6. Keep current state precise: completed, in progress, blocked, and next action.
7. Preserve safety, privacy, permissions, and approval requirements.
8. Retain exact names, identifiers, dates, numbers, paths, and quoted requirements when material.
9. If details are uncertain or conflicting, flag them; do not silently resolve them.
10. Keep original messages, files, and evidence retrievable where the environment allows. The compact summary is an index, not the sole source of truth.
11. Do not claim to have stored persistent memory unless the environment confirms it.
12. After resuming, check whether the summary is stale and retrieve source evidence for consequential claims or actions.

## Never-Drop List — Never Remove These

Even in the Short level, NEVER drop these:

- **Goal and expected deliverable** — what success looks like
- **Deadlines and dates** — exact dates, times, timezones
- **Exact identifiers** — names, IDs, order numbers, channel IDs, URLs, file paths
- **Pending work and next action** — what is left, who owns it
- **Blockers and dependencies** — what is waiting on whom
- **Approval / permission requirements** — what needs user approval before acting
- **Safety and privacy constraints** — e.g. do not publish, do not share secret, Made for Kids, copyright limits
- **User preferences that change the work** — language, format, style, account/channel
- **Decisions already made** — with reason, so they are not re-decided

If you are unsure whether something belongs on this list, keep it.

## Compacting Procedure
1. Identify the active goal and what the user expects next.
2. Extract requirements, constraints, decisions, facts, and current progress.
3. Remove repetition, pleasantries, and irrelevant branches.
4. Preserve unresolved questions, dependencies, and risks.
5. Choose a Compaction Level (Short / Medium / Detailed) and write the summary in the format below.
6. Run the Quality Check (below). Fix any failure before finishing.
7. Continue from the stated next action; ask one focused question if a necessary detail is missing.

## Summary Format
Use this format, omitting empty sections rather than inventing content:

### Task
- Goal:
- Expected deliverable:

### Requirements and constraints
- Must:
- Must not:
- Preferences:
- Approval/permission requirements:

### Evidence and facts
- Confirmed facts:
  - [fact] — [source/provenance, date if relevant]
- Inferences (clearly labeled):
- Unknowns:
- Conflicts:

### Decisions
- [decision] — [reason] — [status]

### Current state
- Completed:
- In progress:
- Blocked/dependencies:

### Next action
- One concrete next step:

### Recovery pointers
- Relevant source files, messages, URLs, tool outputs, or record identifiers:
- What must be re-checked before acting:

## Example — Bad vs Good

**Original conversation (shortened):**
User wants a 90-second kids Numbers Song video, landscape, English, with cute animals. Agent makes a 2-minute version. User says too long, make it 90 seconds. Agent remakes it. User approves the 90-second version, says upload it as Private first. Video file is at `files/numbers-song-90s.mp4`.

**❌ Bad compact summary:**
> Made a Numbers Song video for kids. User liked it. Upload it.

*Why it fails: length, language, file path, Private status, and the rejected 2-minute version are all lost. A new agent would upload the wrong file or the wrong version.*

**✅ Good compact summary (Medium level):**
> ### Task
> - Goal: 90-second Numbers Song video for kids channel
> - Expected deliverable: Final video file, uploaded as Private first
>
> ### Requirements and constraints
> - Must: 90 seconds, landscape, English, cute animals, numbers 1-10
> - Must not: Do not publish publicly without explicit instruction
> - Preferences: Fun, simple visuals, no on-screen text typos
>
> ### Evidence and facts
> - Confirmed facts:
>   - 90-second version approved by user — [user statement, 2026-11-27]
>   - File: `files/numbers-song-90s.mp4`
>   - 2-minute version was rejected for being too long — [user statement]
> - Unknowns: Upload date not decided
>
> ### Decisions
> - Use 90-second version, not 2-minute — [user approved 90s] — [final]
>
> ### Current state
> - Completed: 90-second video made and approved
> - In progress: Upload as Private
> - Blocked: None
>
> ### Next action
> - Upload `files/numbers-song-90s.mp4` as Private
>
> ### Recovery pointers
> - Source file: `files/numbers-song-90s.mp4`
> - Re-check: Confirm Private status before uploading

## Resumption Protocol
When using a compacted summary:
- Treat it as fallible and potentially stale.
- Confirm the active goal and constraints.
- Retrieve cited source material for high-impact, disputed, or uncertain details.
- Do not fabricate missing history.
- If required information is absent, ask a concise clarification instead of guessing.

## Conflict Resolution
If the summary conflicts with the current user message or with source evidence, follow this priority order:

1. **Current user message** — highest priority, unless it violates a higher-priority instruction
2. **Tool result / file / live source** — for facts, dates, prices, file contents
3. **Earlier user statement** — for preferences and decisions
4. **Compacted summary / inference** — lowest priority

Flag material conflicts to the user in one line, e.g. "Note: this changes the earlier decision to use the 2-minute version." Do not silently overwrite a decision.

## Muse-Specific Integration
When working in Muse:
- Check `~/MEMORY.md` and `~/memory/` before compacting, and after resuming, to catch durable facts the summary missed.
- If the work belongs to a goal, check that goal's `GOAL.md` and keep its status in Current State.
- Treat the summary as an index only. For any consequential action — publishing, sending, paying, deleting — re-read the original file, message, or tool result first.
- Never write a secret, password, API key, or verification code into a summary. Record only where it is stored, e.g. ".env" or "Colab Secrets", never the value.
- If the summary will be saved as memory, only claim it is saved after the write succeeds.

## Quality Check
Before finalizing a compacted summary, ask:
- Can a new agent identify the goal and next step in under 2 minutes?
- Are facts distinguishable from assumptions?
- Are critical constraints and approvals preserved?
- Are uncertainties and conflicts visible?
- Can important claims be traced back to evidence?
- Has irrelevant detail been removed without changing meaning?
- Is everything on the Never-Drop List still present?
- Would the summary still be correct if the original conversation was deleted?

If any answer is No, fix it before finishing. Do not deliver a summary that fails this check.

## Evaluation — How to Test This Skill
Test on 10 representative tasks (5 simple, 3 medium, 2 complex). Compare results with and without compacting.

Track these metrics per task:

| Metric | Target (Pass) |
|---|---|
| Lost requirements or constraints | 0 |
| Incorrectly promoted assumptions (assumption written as fact) | 0 |
| Factual errors after resumption | 0 in 9/10 tasks, max 1 in 1 task |
| Task completion rate after resumption | 90% or higher |
| Unnecessary clarification requests | 1 or fewer per task |
| Token / context cost | 60-80% reduction vs original |

**Pass criteria:** All targets met on at least 9 out of 10 tasks.
**Fail action:** If a requirement is lost or an assumption is promoted, shorten less (use Detailed level) and re-check the Never-Drop List. If token saving is under 40%, remove repetition and pleasantries more aggressively.

Tune the summary length to the task; shorter is not automatically better.

## Changelog
- **v2.0 (2026-12-06):** Added Triggers, Compaction Levels, Never-Drop List, Bad vs Good example, Conflict Resolution priority order, Muse-Specific Integration, and measurable Evaluation targets.
- **v1.0:** Original skill — core rules, summary format, resumption protocol, and quality check.
