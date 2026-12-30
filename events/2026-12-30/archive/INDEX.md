# archive/INDEX.md — 2026-12-30 — casey

Derived. Cheap to regenerate. This is the authoritative count for the date, not
the head file (see `events/README.md`, rotation rules).

| segment | range (UTC) | task | event lines |
|---|---|---|---|
| `casey-01.log` | 21:48:05 .. 22:33:30 | package-head-pandit | 20 |
| `casey-02.log` | 23:04:00 .. 23:18:00 | reclass-head-pandit | 10 |
| head `casey.log` | 23:37:00 onward | ledger-split | see head |

Archived total: **30**. Rotated on 2026-12-30T23:38Z because the head reached
5,454 B and the next append would have exceeded the measured write ceiling, which
is the failure this register was built to make visible.

Rollback for both moves: prior head blob `d25358f`, and before that `5d99c4f`.
