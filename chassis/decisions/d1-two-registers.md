# D1 — claim and record are separate files

status: active
stratum: evolution
node: evo:d1-two-registers
why: intent:purpose
date: 2026-12-14
decided_by: sire
stamped_by: phone:casey:t:hub-restructure

## Context

One register was asked to answer two questions with different clocks: who is
busy right now, and what changed last night. The first is present tense and
mutable, the second past tense and immutable. Sharing a file meant every status
flip rewrote history.

## Decision

Split into two registers in one repo. `agents/` holds mutable present-tense
claims, written before work. `events/` holds append-only past-tense records,
written after.

## Consequences

Two questions get answered that one file could not. Cost is a second write per
task, accepted because the second write is one line. The join between the two
registers is where the signal lives, see L2.
