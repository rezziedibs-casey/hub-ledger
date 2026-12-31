# L2 — the gap between registers is the alarm

status: active
confidence: inferred
stratum: evolution
node: evo:l2-absence-is-signal
why: intent:purpose
date: 2026-12-14
stamped_by: phone:casey:t:hub-restructure

## Context

Two registers, claim and record, joined by the task id. The obvious worry was
redundancy between them.

## Lesson

The value is in the join, not either register alone. A live claim with no matching
event means a task died mid-flight. An event with no claim means the lock was
skipped. Neither is visible from inside one file.

## Status of the claim

Still `inferred`. Untested at scale: one agent, one surface, seventeen days. The
scout case, a sealed-memory agent with no desktop, is the real test and has never
run. Recorded as unknown in state:unknown-scout-writes rather than promoted to
verified on the strength of having been right twice.
