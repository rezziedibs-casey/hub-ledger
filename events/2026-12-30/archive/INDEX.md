# archive/INDEX.md — 2026-12-30 — casey

Derived. Cheap to regenerate. This is the authoritative count for the date, not
the head file (see `events/README.md`, rotation rules).

| segment | range (UTC) | task | event lines |
|---|---|---|---|
| `casey-01.log` | 21:48:05 .. 22:33:30 | package-head-pandit | 20 |
| `casey-02.log` | 23:04:00 .. 23:18:00 | reclass-head-pandit | 10 |
| `casey-03.log` | 23:35:09 .. 23:58:00 | ledger-split | 20 |
| head `casey.log` | 00:00:00 | ledger-split close | 2 |

**Date total: 52 event lines.** Archived 50, head 2.

Three rotations on one date. Two were driven by size, the third by the 5,000 B
threshold this work itself adopted at 23:40:28Z — the head reached 5,195 B and the
next append would have exceeded the measured write ceiling. That is the rule firing
as designed, not an incident: a register that cannot be appended non-destructively
is the failure `evo:l5-rotate-dont-rewrite` exists to prevent.

Rollback chain for the head file: `48ed041` → `37d38f3` → `d25358f` → `5d99c4f`.
