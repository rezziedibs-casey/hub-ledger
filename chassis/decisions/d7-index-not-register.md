# D7 — a stratum index is not an append-only register

status: active
stratum: evolution
node: evo:d7-index-not-register
why: intent:purpose
date: 2026-12-31
decided_by: phone:casey:strata-budget
stamped_by: phone:casey:strata-budget

## Context

The budget rule in `manifest:write-budget` says: never send more than 3500 B in
one write, and rotate an append-only register into dated segments at 5000 B.
Neither number answers what happens when a STRATUM file outgrows them.

`chassis/strata/evolution.yaml` reached 9668 B doing exactly that. It is not a
register: it is mutated in place, nodes are edited and superseded rather than
appended, and its value is that a query can find a node by id. Rotation would
break it. Splitting it by id range would break the same lookup. So the node
`state:strata-over-budget` was recorded as an open question rather than patched,
which was the correct call at the time and is now closed.

## Decision

A stratum file is an index of nodes, not a container for prose. The narrative
half of every decision and lesson lives in `chassis/decisions/<record>.md`, one
file per node, written once and never rewritten. The index carries only what a
query needs: id, kind, status, date, name, why, and the record path.

Two consequences follow, and they are the part that generalises.

**The budget has two different meanings and must not share a name.**
`rotate_append_only_at` governs registers, where the escape is to move whole lines
unchanged. A stratum has no such escape, so it is governed by `max_bytes_per_write`
alone, and when it approaches that ceiling the fix is to shorten a `name` or move
prose out, never to write bigger.

**A record file is cheap because it is never edited.** An index line is cheap
because it is short by construction. A 9.7 KB file was neither: it was an index
trying to be a record.

## Consequences

`evolution.yaml` went 9668 B to 4264 B across two commits, 13 nodes, ids and edges
unchanged, nothing deleted (L6). `chassis/decisions/` went from not existing to 13
files averaging about 950 B.

Cost: reading a decision is now two hops instead of one, and an agent that skips
the record file gets a one-line `name` and may act on it as if it were the whole
reason. Mitigated by making `name` a title rather than a summary, and by forbidding
restating fields, so a short name is a signal the record title is wrong.

The same class is still open in `state.yaml` at 5530 B, which is over the write
ceiling and under the rotation threshold, belonging to neither rule. This decision
covers it: its `detail:` blocks are narrative and move to records when it next needs
a write. Not done in this pass, because rewriting a 5.5 KB file to prove a rule
about not rewriting large files is the wrong order of operations.

Proposed for the spec as `hub-chassis/proposals/stratum-index-not-register.md`.
