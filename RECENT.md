# RECENT — last 48 hours

> Generated. Do not hand-edit. Regenerate on any write to `events/`.
> A regeneration commit is **not** an event — `chassis/manifest.yaml` `exclusions`.
> Durable narrative lives in **`LEDGER-GUIDE.md`**, never duplicated here (L1).
> This file is itself bound by the 3500 B write ceiling: a projection that cannot be
> rewritten cheaply is a projection that goes stale. That is evo:d6-two-cadences.

Generated: 2026-12-31T00:56Z · by phone:casey:strata-budget
**Watermark: covers events through 2026-12-31T00:56:00Z** (declared; the observed
commit date of this regeneration is unknowable from inside it, and drift under a UTC
day is not material — `LEDGER-GUIDE.md`).

Window opens 2026-12-28T23:00Z. Sources counted line by line from a listing of
`events/` taken in this turn, never carried from the previous copy:

| register | lines |
|---|---|
| `2026-12-30/archive/casey-01..03.log` | 20 + 10 + 20 |
| `2026-12-30/casey.log` head | 0, pointer |
| `2026-12-31/archive/casey-04.log` | 13 |
| `2026-12-31/casey.log` head | 12 |

**50 + 25 = 75 in window.** Outside: 12-14 (5), 12-15 (54), 12-16 (11), 12-17 (5),
12-21 (16) = 91. **On disk: 166.**

## By task

| tid | events | state |
|---|---|---|
| `package-head-pandit` | 20 | closed |
| `reclass-head-pandit` | 10 | closed |
| `ledger-split` | 33 | closed |
| `strata-budget` | 12 | closing on this commit |

## Destructive — 12 in window, every one names a rollback

Grep `!` across `events/2026-12-3*` for the full table. New since the last
regeneration, all from `strata-budget`:

- `!rewrite` `chassis/strata/evolution.yaml` 9668→5210→4264 B, prose moved to `chassis/decisions/`, 13 nodes, ids unchanged · rb `revert 8960cee`
- `!rewrite` `chassis/strata/state.yaml` 5530→6874 B · **finding**: the commit message claimed 4.2 KB and the file grew 1344 B, breaching both budgets · rb `revert 6a65561`
- `!archive` `2026-12-31` head → `casey-04.log`, 13 lines whole, done **before** the append rather than forced by it · rb `revert d5d72a1`

## Reconcile findings — window only

| check | result |
|---|---|
| PHANTOM: node in log, absent from strata | **2** — `state:uncounted-days`, `state:strata-over-budget` were declared created on 12-30 and never written. Check existed since 12-15, had never been run. Closed by writing the nodes, not editing the log. |
| register past 5000 B, unrotated | 0 |
| stratum past the 3500 B write ceiling | **2** — `state.yaml` 5466, `evolution.yaml` 4264. Not registers, so rotation does not apply; this is the gap filed as `hub-chassis/proposals/stratum-index-not-register.md`. |
| event with no matching claim | **3** — `reclass-head-pandit`, `ledger-split`, `strata-budget` (claim written two commits late). Eighth recurrence of the lock skip. |
| claim released before work ended | **1** — `ledger-split`, four times before the true close. |
| write over budget or silently truncated | **9** — four at 3.0–4.5 KB, one at 6265 of 6390 B, one returned a SHA while HEAD never moved, two state.yaml oversize writes. All caught by read-back. |
| timestamp crossing its own directory | **1** — two 12-31 lines written into the 12-30 register. Relocated, not edited. |
| projection disagreeing with itself | **3** — table summed 57 against an asserted 54; a release line stated 60 for a date holding 50; a commit message stated 4.2 KB for a 6874 B file. |
| destructive event with no rollback | 0 |
| malformed timestamp | 0 |

## Fastest grep

```
grep -h '^2026-12-3[01]T' events/2026-12-3*/*.log events/2026-12-3*/archive/*.log | wc -l
grep -c 'strata-budget' events/2026-12-31/casey.log
```

Anchor on the timestamp, not the separator, and always include `archive/` — the head
alone undercounts the day. `LEDGER-GUIDE.md` rules 6 and 8.
