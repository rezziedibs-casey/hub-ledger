# archive/INDEX.md — 2026-12-30 — casey

Derived. Cheap to regenerate. This is the authoritative count for the date, not
the head file (see `events/README.md`, rotation rules).

| segment | range (UTC) | task | event lines |
|---|---|---|---|
| `casey-01.log` | 21:48:05 .. 22:33:30 | package-head-pandit | 20 |
| `casey-02.log` | 23:04:00 .. 23:18:00 | reclass-head-pandit | 10 |
| head `casey.log` | 23:35:09 .. 23:53:43 | ledger-split | 17 |

**Date total: 47 event lines.** Archived 30, head 17.

Rotated on 2026-12-30T23:38Z because the head reached 5,454 B and the next append
would have exceeded the measured write ceiling, which is the failure this register
was built to make visible. Second rotation of the same date at 23:53Z for
`chassis/events.log`, recorded in that file's own archive.

Rollback chain for the head file: `37d38f3` → `d25358f` → `5d99c4f`.
