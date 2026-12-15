# RECENT — last 48 hours

> Generated file. Do not hand-edit. Regenerate on any write to `events/`.
> A regeneration commit is **not** itself an event — see `chassis/manifest.yaml`
> `exclusions`. This file is a projection over the log, not work on the repo.

Generated: 2026-12-15T10:05Z · by phone:casey:t:hub-audit
Sources: `events/2026-12-14/casey.log` (5 lines) + `events/2026-12-15/casey.log` (30 lines)
**Watermark: covers events through 2026-12-15T10:03Z.**

## Destructive actions (grep `!`) — 8 in 48h, all with a named rollback

| ts | actor | repo | action | outcome | rollback |
|---|---|---|---|---|---|
| 2026-12-14T22:12Z | phone:casey | hub-chassis | `!overwrite` CHANGELOG.md | reverted | `revert 10ff7f3` |
| 2026-12-15T00:32Z | phone:casey | hub-ledger | `!rename` (attempted) | partial — no phone route | superseded below |
| 2026-12-15T00:43Z | phone:casey | hub-ledger | `!overwrite` casey.log | ok, self-reported | `revert` |
| 2026-12-15T08:20Z | phone:casey | hub-conventions | `!overwrite` SEED.md | ok | `revert cf4326e` |
| 2026-12-15T09:56Z | **human** | hub-work | `!rename` → hub-ledger | ok | `!rename` back |
| 2026-12-15T09:56Z | phone:casey | hub-conventions | `!overwrite` SEED.md | ok | `revert f194b9c` |
| 2026-12-15T09:58Z | phone:casey | hub-ledger | `!overwrite` RECENT.md | ok | `revert 44fdd77` |
| 2026-12-15T10:00Z | phone:casey | hub-ledger | `!overwrite` RECENT.md | ok | `revert 0117380` |

The 22:12Z line is the origin of law 11: an agent replaced a file it had not read,
destroyed a changelog entry, and recovered it from history.

## Reconcile findings

| check | result |
|---|---|
| claim older than 24h with no event | **none** |
| destructive event with no rollback | **none** |
| event with no matching claim | **`t:seed-audit`** — 2 events, never claimed |
| claim older than newest event naming its tid | **none** (fixed this push) |
| RECENT.md watermark present | yes, 10:03Z |

`t:seed-audit` is the inverse failure: work recorded without a claim. The claim
register only prevents collisions if agents write to it, so an unclaimed task means
the lock was decorative and only the black box was working. Open design question,
not a bug to patch silently: either claims are mandatory, or they are advisory for
read-mostly work and the reconcile should say so.

## By task — 35 events, 5 flagged `backfill: true`

| tid | repos touched | events | state |
|---|---|---|---|
| `t:chassis-v2` | hub-chassis | 2 | done |
| `t:hub-restructure` | hub-ledger, hub-registry, hub-conventions, hub-chassis, workspace, memory | 16 | done |
| `t:seed-audit` | hub-conventions, workspace | 2 | **unclaimed** |
| `t:hub-audit` | hub-ledger, hub-conventions, hub-registry, workspace, memory | 15 | done |

## Reading this at 2am

1. Grep `!` for everything risky.
2. Grep a `tid` for everything one task touched.
3. A live claim with no event means an agent died mid-flight.
4. An event with no claim means an agent skipped the lock — see `t:seed-audit`.
5. Trust the watermark, not the generation time.

## What this file got wrong before

The 00:33Z version counted 7 events where there were 20, listed the rename as
awaiting Sire after it had landed, and carried no watermark. It was a hand-kept
summary pretending to be generated. The counts above were derived by reading both
log files line by line and cross-checking the totals, not carried over.
