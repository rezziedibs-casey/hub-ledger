# archive/INDEX.md — 2026-12-30 — casey

Derived. Cheap to regenerate. This is the authoritative count for the date, not
the head file (see `events/README.md`, rotation rules).

| segment | range (UTC) | task | event lines |
|---|---|---|---|
| `casey-01.log` | 21:48:05 .. 22:33:30 | package-head-pandit | 20 |
| `casey-02.log` | 23:04:00 .. 23:18:00 | reclass-head-pandit | 10 |
| `casey-03.log` | 23:35:09 .. 23:58:00 | ledger-split | 20 |
| head `casey.log` | — | pointer only | 0 |

**Date total: 50 event lines.** All archived; the head is an empty pointer.

Three rotations on one date. Two were driven by size, the third by the 5,000 B
threshold this work itself adopted at 23:40:28Z — the head reached 5,195 B and the
next append would have exceeded the measured write ceiling. That is the rule firing
as designed, not an incident.

Two lines stamped 2026-12-31T00:00:00Z were written here by mistake and relocated to
`../2026-12-31/casey.log` content-unchanged. A date directory must contain only lines
whose own timestamps fall in that date; the directory is the claim, not the file that
happened to be open.

Rollback chain for the head file: `cf93325` → `48ed041` → `37d38f3` → `d25358f` → `5d99c4f`.
