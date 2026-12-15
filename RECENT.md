# RECENT — last 48 hours

> Generated file. Do not hand-edit. Regenerate on any write to `events/`.
> A regeneration commit is **not** itself an event — see `chassis/manifest.yaml`
> `exclusions`. This file is a projection over the log, not work on the repo.

Generated: 2026-12-15T14:48Z · by phone:casey:t:sync-drift
Sources, counted line by line, not carried over:
`2026-12-14/casey.log` (5) + `2026-12-15/casey.log` HEAD (9)
+ `archive/casey-01` (14) + `casey-02` (12) + `casey-03` (7) + `casey-04` (12) = **59 lines**
**Watermark: covers events through 2026-12-15T14:46Z.**

## Destructive actions (grep `!`) — 13 in 48h, all with a named rollback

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

The 22:12Z line is the origin of law 11: an agent replaced a file it had not read,
destroyed a changelog entry, and recovered it from history.

## Reconcile findings

| check | result |
|---|---|
| claim older than 24h with no event | none — `holds` is empty |
| destructive event with no rollback | none |
| event with no matching claim | **`t:seed-audit`** (2, never claimed) · `t:error-audit` (claimed 1 min late) · `t:sync-drift` (claim stamped 14:04Z, landed 14:34Z) |
| PHANTOM node in events.log, absent from a stratum | none outstanding |
| register past ~6KB, unrotated | none — head 4710 B |
| **stale assertion in a file that records staleness** | **open** — see below |

### Open finding: archive headers say "of 3", there are 4 segments

`casey-01`, `-02`, `-03` each declare themselves part of a three-segment archive.
Segment 04 exists. The count was true at 11:04Z and nobody rewrote it.

Deliberately **not** fixed now. Each fix is a whole-file rewrite of a 4–5 KB segment
plus its own event line, which is churn against a comment that will be rewritten
correctly at the next rotation anyway. Fix trigger: next time `events/2026-12-15/`
rotates. Recorded here so the deferral is visible rather than silent — an unfixed
stale fact with a named trigger is a managed risk; one nobody wrote down is the same
bug that started this whole protocol on 2026-12-14.

## The failure class this register exists to show

Five errors by one agent inside 24 hours, all caught by the register rather than by a
human noticing. All one shape: **a statement about state produced without checking
state.**

1. **Pre-written events** (00:43Z, 10:08Z). Lines describing actions before they ran.
2. **Silent write truncation** (~10:00Z). Two writes cut off mid-content; the API
   committed what arrived and reported success. Nothing detected it.
3. **Phantom nodes** (10:57Z). The log asserted two nodes existed. Neither did.
4. **Claim stamped with a planned time** (14:34Z). Caught by reading the commit date.
5. **Deleting an unread copy** (avoided). Reading first found two lines that existed
   nowhere else. Had I synced-then-deleted as planned, they would be gone.

Fixes in force: read back after every whole-file write · ~6KB write budget · rotate
append-only registers at ~6–8KB · PHANTOM check · write the file then write the line ·
never describe a fix you have not applied · **read a copy before deleting it.**
Full text: `hub-conventions/AGENTS.md` §Write safety, §Delete safety.

## By task — 59 events, 5 flagged `backfill: true`

| tid | repos touched | events | state |
|---|---|---|---|
| `t:chassis-v2` | hub-chassis | 2 | done |
| `t:hub-restructure` | hub-ledger, hub-registry, hub-conventions, hub-chassis, workspace, memory | 16 | done |
| `t:seed-audit` | hub-conventions, workspace | 2 | **never claimed** |
| `t:hub-audit` | hub-ledger, hub-conventions, hub-registry, workspace, memory | 21 | done |
| `t:error-audit` | hub-ledger, hub-conventions | 9 | done |
| `t:sync-drift` | hub-conventions, hub-chassis, hub-ledger, workspace, phone | 9 | done |

## Reading this at 2am

1. Grep `!` for everything risky.
2. Grep a `tid` for everything one task touched.
3. A live claim with no event means an agent died mid-flight.
4. An event with no claim means an agent skipped the lock.
5. Trust the watermark, not the generation time.
6. **Counting only the head file undercounts the day by 45 lines.** Six files hold
   2026-12-15's record.

## What this file got wrong before

00:33Z counted 7 events where there were 20. 10:05Z was accurate but obsolete within an
hour, undone by a rotation it did not know about. Both fixed by deriving every number
here from reading all six log files in this turn.
