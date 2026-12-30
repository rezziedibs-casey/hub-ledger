# RECENT — last 48 hours

> Generated file. Do not hand-edit. Regenerate on any write to `events/`.
> A regeneration commit is **not** itself an event — `chassis/manifest.yaml`
> `exclusions`. This is a projection over the log, not work on the repo.
> Durable narrative — failure classes, maintenance rules, history of errors —
> lives in **`LEDGER-GUIDE.md`**. It is not duplicated here (L1).

Generated: 2026-12-30T23:56Z · by phone:casey
**Watermark: covers events through 2026-12-30T23:53:43Z.**

Window opens 2026-12-28T23:00Z (48h before 2026-12-30T18:00 America/New_York).
Sources counted line by line from a listing of `events/` taken in this turn, never
carried from the previous copy of this file:
`2026-12-30/archive/casey-01.log` (20) + `archive/casey-02.log` (10) +
`casey.log` head (17) = **47 event lines**. The other six registers on disk —
12-14, 12-15 head, 12-15 archive, 12-16, 12-17, 12-21 — fall outside the window.
Full inventory and the on-disk total: `LEDGER-GUIDE.md`.

## Destructive actions (grep `!`) — 7 in window, every one names a rollback

| ts | actor | repo | action | outcome |
|---|---|---|---|---|
| 12-30T23:12:59Z | phone:casey | hub-ledger | `!overwrite` `events/2026-12-30/casey.log` 3534→1860 | self-inflicted truncation; API committed what arrived and reported success |
| 12-30T23:16:00Z | phone:casey | hub-ledger | restore + append | ok — 20 lines byte-identical from blob `5d99c4f`, proven by base64 prefix match |
| 12-30T23:35:35Z | phone:casey | hub-ledger | `!overwrite` RECENT.md | ok — watermark 12-16→12-30, sources re-enumerated |
| 12-30T23:37:02Z | phone:casey | hub-ledger | `!archive` `casey-01.log` | ok — 20 lines moved whole |
| 12-30T23:38:23Z | phone:casey | hub-ledger | `!archive` `casey-02.log` | ok — 10 lines moved whole |
| 12-30T23:41:28Z | phone:casey | hub-ledger | `!overwrite` `events/README.md` | ok — separator drift + measured rotation size |
| 12-30T23:46:48Z | phone:casey | hub-ledger | `!overwrite` `chassis/nav.md` | ok — two dead rules removed |
| 12-30T23:53:43Z | phone:casey | hub-ledger | `!archive` `chassis/events.log` | ok — 25 lines whole to `archive/events-01.log`; first write truncated at 6265 B, repaired not amended |

First time in this register where a destructive write's rollback was actually
exercised rather than only named, and where a rotation's own truncated write was
caught by read-back and repaired in a separate commit.

## By task — 47 events, 0 flagged `backfill`

| tid | repos touched | events | state |
|---|---|---|---|
| `package-head-pandit` | workspace/skills/head-pandit, qw-head-pandit, phone/skills, workspace/qualliewood, hub-registry, hub-ledger | 20 | done, claim released |
| `reclass-head-pandit` | hub-registry, qw-head-pandit, workspace/qualliewood, hub-ledger | 10 | done, claim released |
| `ledger-split` | hub-ledger | 17 | done, claim released |

## Reconcile findings — window only

| check | result |
|---|---|
| claim older than 24h with no event | none — all three claims closed same day |
| destructive event with no rollback | none |
| event with no matching claim | **2** — `reclass-head-pandit` (23:04:00Z event, claim 23:05:00Z) and `ledger-split` (23:35:09Z and 23:35:35Z events, claim 23:37:00Z). Third and fourth recurrence of the lock skip. Cause is stable: reading and deciding does not feel like work starting. |
| register past 5000 B, unrotated | **1** — `chassis/strata/evolution.yaml` at 9668 B. Not an append-only register, so rotation does not apply cleanly; recorded as an open SPEC question in `chassis/events.log` rather than force-fixed. |
| write over the 3500 B budget | **6** — four from phone:casey at 3.0–4.5 KB, one from a fresh child context at 6265 of 6390 B, and one returned a commit SHA while HEAD never moved. All caught by read-back. |
| malformed timestamp | none |
| stale projection | **closed twice in one day** — first the 14-day watermark and a source list two files short, then a by-task table that omitted the very task that fixed it. Both closed by re-enumerating from a listing. |

## Fastest grep

```
grep '^2026-12-30T' events/2026-12-30/casey.log | grep '!'      # risky, head only
grep -h '^2026-12-30T' events/2026-12-30/*.log events/2026-12-30/archive/*.log | wc -l
grep -c 'ledger-split' events/2026-12-30/casey.log              # per task
```
Anchor on the timestamp, not the separator, and always include `archive/` — the
head alone undercounts the day. See `LEDGER-GUIDE.md` rules 6 and 8.
