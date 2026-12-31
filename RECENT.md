# RECENT — last 48 hours

> Generated file. Do not hand-edit. Regenerate on any write to `events/`.
> A regeneration commit is **not** itself an event — `chassis/manifest.yaml`
> `exclusions`. This is a projection over the log, not work on the repo.
> Durable narrative — failure classes, maintenance rules, history of errors —
> lives in **`LEDGER-GUIDE.md`**. It is not duplicated here (L1).

Generated: 2026-12-31T00:19Z · by phone:casey
**Watermark: covers events through 2026-12-31T00:19:00Z** (declared; the observed
commit date of this regeneration is unknowable from inside it, and under the rule in
`LEDGER-GUIDE.md` that drift is not material unless it crosses a UTC day).

Window opens 2026-12-28T23:00Z (48h before 2026-12-30T19:00 America/New_York).
Sources counted line by line from a listing of `events/` taken in this turn, never
carried from the previous copy of this file:

| register | lines |
|---|---|
| `2026-12-30/archive/casey-01.log` | 20 |
| `2026-12-30/archive/casey-02.log` | 10 |
| `2026-12-30/archive/casey-03.log` | 20 |
| `2026-12-30/casey.log` head | 0, pointer |
| `2026-12-31/casey.log` | 13 |

**50 + 13 = 63 event lines in window.** Outside it: 12-14 (5), 12-15 head (0) and
archive (54), 12-16 (11), 12-17 (5), 12-21 (16) = 91. **On disk: 154.** Inventory and
drift rules in `LEDGER-GUIDE.md`.

## Destructive actions (grep `!`) — 9 in window, every one names a rollback

| ts | actor | repo | action | outcome |
|---|---|---|---|---|
| 12-30T23:12:59Z | phone:casey | hub-ledger | `!overwrite` `events/2026-12-30/casey.log` 3534→1860 | self-inflicted truncation; API committed what arrived and called it success |
| 12-30T23:35:35Z | phone:casey | hub-ledger | `!overwrite` RECENT.md | ok — watermark 12-16→12-30, sources re-enumerated |
| 12-30T23:37:02Z | phone:casey | hub-ledger | `!archive` `casey-01.log` | ok — 20 lines moved whole |
| 12-30T23:38:23Z | phone:casey | hub-ledger | `!archive` `casey-02.log` | ok — 10 lines moved whole |
| 12-30T23:41:28Z | phone:casey | hub-ledger | `!overwrite` `events/README.md` | ok — separator drift + measured rotation size |
| 12-30T23:46:48Z | phone:casey | hub-ledger | `!overwrite` `chassis/nav.md` | ok — two dead rules removed |
| 12-30T23:53:43Z | phone:casey | hub-ledger | `!archive` `chassis/events.log` | ok — 25 lines whole; first write truncated at 6265 B, repaired not amended |
| 12-31T00:00:00Z | phone:casey | hub-ledger | `!archive` head → `casey-03.log` | ok — 20 lines whole, third rotation of one date |
| 12-31T00:00:00Z | phone:casey | hub-ledger | `!move` 2 lines 12-30 → 12-31 | ok — content unchanged, directory must match timestamp |

The 23:16:00Z restore is not counted above: it is the rollback of the 23:12:59Z act,
not a new one. First time in this register where a rollback was exercised rather than
only named, where a rotation's own truncated write was caught by read-back and repaired
in a separate commit, and where a child context caught the parent's timestamp defect.

## By task — 63 events, 0 flagged `backfill`

| tid | repos touched | events | state |
|---|---|---|---|
| `package-head-pandit` | workspace/skills/head-pandit, qw-head-pandit, phone/skills, workspace/qualliewood, hub-registry, hub-ledger | 20 | closed |
| `reclass-head-pandit` | hub-registry, qw-head-pandit, workspace/qualliewood, hub-ledger | 10 | closed |
| `ledger-split` | hub-ledger | 33 | closed |

## Reconcile findings — window only

| check | result |
|---|---|
| claim older than 24h with no event | none — all three claims closed |
| destructive event with no rollback | none |
| event with no matching claim | **2** — `reclass-head-pandit` and `ledger-split` both landed events before their claim. Sixth and seventh recurrence of the lock skip. |
| claim released before work ended | **1** — `ledger-split` released at 23:43Z, then 00:00Z, then 00:06:30Z, then truly at 00:17:00Z. Inverse of a pre-written record. |
| register past 5000 B, unrotated | **1** — `chassis/strata/evolution.yaml` 9668 B. Not append-only, so rotation does not apply cleanly; recorded as an open SPEC question, not force-fixed. |
| write over the 3500 B budget | **7** — four from phone:casey at 3.0–4.5 KB, one from a fresh child context at 6265 of 6390 B, one returned a SHA while HEAD never moved. All caught by read-back. |
| timestamp crossing its own directory | **1** — two lines stamped 12-31 written into the 12-30 register. Relocated, not edited. |
| projection disagreeing with itself | **2** — table summed 57 against an asserted 54; then a release line stated 60 for a date holding 50. Both carried arithmetic, not carried file lists. |
| malformed timestamp | none |

## Fastest grep

```
grep -h '^2026-12-3[01]T' events/2026-12-3*/*.log events/2026-12-3*/archive/*.log | wc -l
grep -c 'ledger-split' events/2026-12-30/archive/casey-03.log
```
Anchor on the timestamp, not the separator, and always include `archive/` — the head
alone undercounts the day. See `LEDGER-GUIDE.md` rules 6 and 8.
