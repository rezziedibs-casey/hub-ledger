# RECENT — last 48 hours

> Generated file. Do not hand-edit. Regenerate on any write to `events/`.
> A regeneration commit is **not** itself an event — see `chassis/manifest.yaml`
> `exclusions`. This file is a projection over the log, not work on the repo.

Generated: 2026-12-16T00:06Z · by phone:casey:t:chassis-close
Sources, counted line by line, not carried over:
`2026-12-14/casey.log` (5) + `2026-12-15` HEAD (0, rotated) + `archive/casey-01…05`
(14 + 12 + 7 + 12 + 9 = 54) + `2026-12-16/casey.log` (11) = **70 lines**
**Watermark: covers events through 2026-12-16T00:06Z.**

## Destructive actions (grep `!`) — 19 in 48h, all with a named rollback

| ts | actor | repo | action | outcome |
|---|---|---|---|---|
| 12-14T22:12Z | phone:casey | hub-chassis | `!overwrite` CHANGELOG.md | reverted |
| 12-15T00:32Z | phone:casey | hub-ledger | `!rename` (attempted) | partial — no phone route |
| 12-15T00:43Z | phone:casey | hub-ledger | `!overwrite` casey.log | ok, self-reported |
| 12-15T08:20Z | phone:casey | hub-conventions | `!overwrite` SEED.md | ok |
| 12-15T09:56Z | **human** | hub-work | `!rename` → hub-ledger | ok, observed |
| 12-15T09:56Z | phone:casey | hub-conventions | `!overwrite` SEED.md | ok |
| 12-15T09:58Z | phone:casey | hub-ledger | `!overwrite` RECENT.md | ok |
| 12-15T10:00Z | phone:casey | hub-ledger | `!overwrite` RECENT.md | ok |
| 12-15T10:08Z | phone:casey | hub-ledger | `!overwrite` casey.log | ok, self-reported |
| 12-15T11:01Z | phone:casey | hub-ledger | `!archive` segments 01–02 | ok |
| 12-15T11:02Z | phone:casey | hub-ledger | `!archive` segment 03 | ok |
| 12-15T14:39Z | phone:casey | workspace | `!delete` 2 duplicate files | ok, trash 30d |
| 12-15T14:45Z | phone:casey | hub-ledger | `!archive` segment 04 | ok |
| 12-16T00:02Z | phone:casey | hub-ledger | `!overwrite` strata/evolution.yaml | ok, 6922 B over budget, verified |
| 12-16T00:02Z | phone:casey | hub-ledger | `!overwrite` strata/intent.yaml | ok |
| 12-16T00:02Z | phone:casey | hub-ledger | `!overwrite` events/README.md | ok |
| 12-16T00:03Z | phone:casey | workspace | `!delete` github/SEED.md | ok, trash 30d |
| 12-16T00:04Z | phone:casey | hub-ledger | `!archive` segment 05 | ok |
| 12-16T00:05Z | phone:casey | hub-ledger | `!overwrite` 2026-12-15 head → pointer | ok, no lines lost |

The 22:12Z line is the origin of law 11: an agent replaced a file it had not read,
destroyed a changelog entry, and recovered it from history.

## Reconcile findings

| check | result |
|---|---|
| claim older than 24h with no event | none — `holds` closes with this task |
| destructive event with no rollback | none |
| event with no matching claim | **`t:seed-audit`** (2, never claimed) · `t:error-audit` (claimed 1 min late) · `t:sync-drift` (claim stamped 14:04Z, landed 14:34Z) |
| PHANTOM node in events.log, absent from a stratum | none — `events:readme` is the file itself, not a node |
| register past ~8KB, unrotated | none — 2026-12-15 fully rotated, head is a 348 B pointer |
| write over the 6KB budget | **1** — evolution.yaml at 6922 B, read back and complete. The budget is a truncation guard; exceeding it is permitted when verified |
| malformed timestamp | **1** — `2026-16T00:02Z` in the 12-16 log, missing the day. Corrected by append, per L6 |
| stale assertion in a file that records staleness | **closed** — see below |

### Closed: the "of 3" archive headers

Segments 01–04 declared themselves part of a three-segment archive; there are now
five. **Not rewritten** — that is four destructive acts against an append-only
register to fix a comment. Fixed at the schema instead: `of N` is removed from the
segment template, and the authoritative count lives in `archive/INDEX.md`, a derived
file that is cheap to regenerate. Segment 05 already follows the new template.
Recorded as `evo:l5-rotate-dont-rewrite`.

## The failure class this register exists to show

Six errors by one agent inside 30 hours, all caught by the register rather than by a
human noticing. All one shape: **a statement about state produced without checking
state.**

1. **Pre-written events** (00:43Z, 10:08Z). Lines describing actions before they ran.
2. **Silent write truncation** (~10:00Z). Two writes cut off mid-content; the API
   committed what arrived and reported success. Nothing detected it.
3. **Phantom nodes** (10:57Z). The log asserted two nodes existed. Neither did.
4. **Claim stamped with a planned time** (14:34Z). Caught by reading the commit date.
5. **Deleting an unread copy** (avoided). Reading first found two lines that existed
   nowhere else. Had I synced-then-deleted as planned, they would be gone.
6. **A dead rule cited as authority** (00:02Z). `evo:d2-per-task` still asserted
   per-task granularity eleven hours after the remote superseded it, and an intent
   node repeated it. Same class as leaving `hub-work` in SEED.md after the rename.

Fixes in force: read back after every whole-file write · ~6KB write budget · rotate
append-only registers at ~6–8KB · PHANTOM check · write the file then write the line ·
never describe a fix you have not applied · **read a copy before deleting it** ·
**grep the strata for a rule before writing the rule** · a claim timestamp is a
declaration, the commit date is the only observation.
Full text: `hub-conventions/AGENTS.md` §Write safety, §Delete safety.

## By task — 70 events, 5 flagged `backfill: true`

| tid | repos touched | events | state |
|---|---|---|---|
| `t:chassis-v2` | hub-chassis | 2 | done |
| `t:hub-restructure` | hub-ledger, hub-registry, hub-conventions, hub-chassis, workspace, memory | 16 | done |
| `t:seed-audit` | hub-conventions, workspace | 2 | **never claimed** |
| `t:hub-audit` | hub-ledger, hub-conventions, hub-registry, workspace, memory | 21 | done |
| `t:error-audit` | hub-ledger, hub-conventions | 9 | done |
| `t:sync-drift` | hub-conventions, hub-chassis, hub-ledger, workspace, phone | 9 | done |
| `t:chassis-close` | hub-ledger, workspace | 11 | done |

## Reading this at 2am

1. Grep `!` for everything risky.
2. Grep a `tid` for everything one task touched.
3. A live claim with no event means an agent died mid-flight.
4. An event with no claim means an agent skipped the lock.
5. Trust the watermark, not the generation time.
6. **The day's record is not in the day's head file.** 2026-12-15's head is empty;
   all 54 lines are in `archive/`, counted in `archive/INDEX.md`. Counting only the
   head undercounts the day by 54.
7. A segment header's self-description may be wrong. The count lives in INDEX.md.

## What this file got wrong before

00:33Z counted 7 events where there were 20. 10:05Z was accurate but obsolete within
an hour, undone by a rotation it did not know about. 14:48Z said 59 lines across six
files; the true figure after this rotation is 70 across seven. Every number here is
derived from reading all seven log files in this turn.
