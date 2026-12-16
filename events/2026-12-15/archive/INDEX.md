# archive index — events/2026-12-15/

> Derived file. Regenerate on any rotation. This is the ONLY place the segment
> total lives; segment headers state their own range and never the count, because
> a count inside an immutable record goes stale the moment the record grows.

| segment | bytes | event lines | range (UTC) | tid coverage |
|---|---|---|---|---|
| `casey-01.log` | 4444 | 14 | 00:31Z – ~08:20Z | hub-restructure, seed-audit |
| `casey-02.log` | 4831 | 12 | ~08:20Z – ~09:58Z | hub-audit |
| `casey-03.log` | 3515 | 7 | ~09:58Z – ~11:01Z | hub-audit, error-audit |
| `casey-04.log` | 5472 | 12 | ~11:01Z – 14:34Z | error-audit, sync-drift |
| `casey-05.log` | 4792 | 9 | 14:34Z – 14:46Z | sync-drift |
| HEAD `casey.log` | ~330 | 0 | empty — day fully rotated at 00:04Z on the 16th | — |
| **day total** | **23054** | **54** | | |

Plus `events/2026-12-14/casey.log` (5 lines, 5 flagged `backfill: true`) and
`events/2026-12-16/casey.log` for the following day.

## Known defect, deliberately not rewritten

Segments 01–04 each carry a header line declaring themselves part of a
**three**-segment archive. The count was true at 11:04Z when written and became
false at 14:45Z when 04 was created; segment 05 does not repeat the mistake. The
old headers are **not** rewritten: repairing a comment costs four destructive
rewrites of an append-only register, which is the exact act the register forbids.
The template is fixed instead (see `../../README.md`), so no future segment can be
wrong this way, and this table is correct and cheap to regenerate.

Recorded as `evo:l5-rotate-dont-rewrite`.

## Rotation rule

Rotate the head into the next segment when it passes ~8KB on disk, or when the
pending append would exceed ~6KB in one write — whichever comes first. Rotation is
logged as `!archive` with `rb:delete-file`, and content moves unchanged. The empty
head file is kept as a pointer rather than deleted, so a reader who arrives looking
for the 15th finds the answer instead of a missing path.
