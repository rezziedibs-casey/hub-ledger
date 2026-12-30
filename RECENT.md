# RECENT — last 48 hours

> Generated file. Do not hand-edit. Regenerate on any write to `events/`.
> A regeneration commit is **not** itself an event — `chassis/manifest.yaml`
> `exclusions`. This is a projection over the log, not work on the repo.
> Durable narrative — failure classes, maintenance rules, history of errors —
> lives in **`LEDGER-GUIDE.md`**. It is not duplicated here (L1).

Generated: 2026-12-30T23:38Z · by phone:casey
**Watermark: covers events through 2026-12-30T23:18:00Z.**

Window opens 2026-12-28T23:00Z (48h before 2026-12-30T18:00 America/New_York).
Sources counted line by line from a listing of `events/` taken in this turn, not
carried from the previous copy of this file: `2026-12-30/casey.log` (30) =
**30 event lines**. The other six registers on disk, 12-14, 12-15 head, 12-15
archive, 12-16, 12-17, 12-21, fall outside the window. Full inventory and the
121-line total: `LEDGER-GUIDE.md`.

## Destructive actions (grep `!`) — 1 in window, rollback exercised

| ts | actor | repo | action | outcome |
|---|---|---|---|---|
| 12-30T23:12:59Z | phone:casey | hub-ledger | `!overwrite` `events/2026-12-30/casey.log` 3534→1860 | self-inflicted truncation; API committed what arrived and reported success |
| 12-30T23:16:00Z | phone:casey | hub-ledger | restore + append | ok — 20 prior lines byte-identical from blob `5d99c4f`, proven by base64 prefix match, not eyeballed |

First time in this register where a destructive write's rollback was actually
exercised rather than only named.

## By task — 30 events, 0 flagged `backfill`

| tid | repos touched | events | state |
|---|---|---|---|
| `package-head-pandit` | workspace/skills/head-pandit, qw-head-pandit, phone/skills, workspace/qualliewood, hub-registry, hub-ledger | 20 | done, claim released |
| `reclass-head-pandit` | hub-registry, qw-head-pandit, workspace/qualliewood, hub-ledger | 10 | done, claim released |

## Reconcile findings — window only

| check | result |
|---|---|
| claim older than 24h with no event | none — both claims closed same day |
| destructive event with no rollback | none |
| event with no matching claim | **1** — `reclass-head-pandit` claim at 23:05:00Z was written *after* the 23:04:00Z registry update. Same shape as 12-15 00:43Z, recurred. |
| register past ~8KB, unrotated | none — today's head at 5,454 B |
| write over budget | **4** — `qw-head-pandit` 05 and 06 pushed truncated, `verification.yaml` failed 3× at ~4.5 KB, `intent.yaml` failed 4× at ~3 KB. Two landed with real commit SHAs while HEAD never moved. |
| malformed timestamp | none |
| stale projection | **closed** — this file was 14 days behind and its source list was two files short. Split into two cadences instead of patched. |

## Fastest grep

```
grep '^2026-12-30T' events/2026-12-30/casey.log | grep '!'     # risky
grep -c 'package-head-pandit' events/2026-12-30/casey.log      # per task
```
Anchor on the timestamp, not the separator — see `LEDGER-GUIDE.md` rule 8.
