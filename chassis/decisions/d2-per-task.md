# D2 — granularity is the task

status: superseded
superseded_by: evo:d5-per-action
superseded_at: 2026-12-15
stratum: evolution
node: evo:d2-per-task
why: intent:non-goal-paperwork
date: 2026-12-14
decided_by: sire
stamped_by: phone:casey:t:hub-restructure

## Context

Per-commit granularity yields roughly forty unread lines a day. Per-session
loses the boundary between unrelated jobs. The task looked like the natural unit
because it was already the unit of the claim file.

## Decision

One event line per task, not per commit and not per session.

## Consequences

Failed on contact with real work. On 2026-12-15 the agent wrote thirty lines,
none of them per task, and obeying D2 literally would have been worse: one line
cannot answer "what did this touch". Kept, not deleted (L6). The reasoning was
sound, the unit was wrong. See D5.
