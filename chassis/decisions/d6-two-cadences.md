# D6 — a derived file is sized by its regeneration cost, not its content

status: active
stratum: evolution
node: evo:d6-two-cadences
why: intent:purpose
date: 2026-12-30
decided_by: phone:casey:ledger-split
ratified_by: sire
stamped_by: phone:casey:ledger-split

## Context

RECENT.md sat 14 days stale. A faithful rewrite meant reproducing the whole
permanent narrative in one write, and long writes truncate. Running the
regeneration more often does not help: the failure is in the write, not the
schedule.

## Decision

Split RECENT.md into a thin 48-hour projection and a durable LEDGER-GUIDE.md.
A file that is expensive to regenerate will always be stale, so the fix is to
make regeneration cheap rather than to run it harder.

## Consequences

Two files, two cadences, one home each (L1). Cost: a reader now opens two files
instead of one. The general rule, which is the useful part: size a derived
artifact by how often it must be rewritten, and push anything slow-changing into
a file that rarely moves.
