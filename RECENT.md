# RECENT — last 48 hours

> Generated file. Do not hand-edit. Regenerate on any write to `events/`.

Generated: 2026-12-15T10:00Z · by phone:casey:t:hub-audit
Sources: `events/2026-12-14/casey.log` (5 lines) + `events/2026-12-15/casey.log` (26 lines)
**Watermark: covers events through 2026-12-15T09:59Z.** The commit that regenerates
this file is logged in `events/` *after* that point, deliberately — the record must
stay complete even though the summary cannot describe its own making. Read the
watermark, not the generation time, to know how stale this is.

## Destructive actions (grep `!`)

| ts | actor | repo | action | outcome | rollback |
|---|---|---|---|---|---|
| 2026-12-14T22:12Z | phone:casey | hub-chassis | `!overwrite` CHANGELOG.md | reverted | `revert 10ff7f3` |
| 2026-12-15T00:32Z | phone:casey | hub-ledger | `!rename` (attempted) | partial — no phone route | superseded below |
| 2026-12-15T00:43Z | phone:casey | hub-ledger | `!overwrite` events/2026-12-15/casey.log | ok, self-reported | `revert` |
| 2026-12-15T08:20Z | phone:casey | hub-conventions | `!overwrite` SEED.md | ok | `revert cf4326e` |
| 2026-12-15T09:56Z | **human** | hub-work | `!rename` → hub-ledger | ok | `!rename` back |
| 2026-12-15T09:56Z | phone:casey | hub-conventions | `!overwrite` SEED.md | ok | `revert f194b9c` |
| 2026-12-15T09:58Z | phone:casey | hub-ledger | `!overwrite` RECENT.md | ok | `revert 44fdd77` |

Seven destructive lines in 48 hours, all with a named rollback. The 22:12Z line is
the origin of law 11: an agent replaced a file it had not read, destroyed a changelog
entry, and recovered it from history.

## Reconcile findings

| check | result |
|---|---|
| claim older than 24h with no event | **none** |
| destructive event with no rollback | **none** |
| event with no matching claim | **`t:seed-audit`** — 2 events, never claimed |
| claim older than newest event naming its tid | **none** (fixed this push) |
| RECENT.md watermark | present, 09:59Z |

`t:seed-audit` is the inverse failure: work recorded without a claim. The claim
register only prevents collisions if agents actually write to it, so an unclaimed
task means the lock was decorative and only the black box was working. Either claim
retroactively or accept claims as advisory for read-mostly work. That is an open
design question, not a bug to patch silently.

## By task

| tid | repos touched | events | state |
|---|---|---|---|
| `t:chassis-v2` | hub-chassis | 2 | done |
| `t:hub-restructure` | hub-ledger, hub-registry, hub-conventions, hub-chassis, workspace, memory | 16 | done |
| `t:seed-audit` | hub-conventions, workspace | 2 | **unclaimed** |
| `t:hub-audit` | hub-ledger, hub-conventions, hub-registry, workspace, memory | 11 | done |

31 events total. 5 flagged `backfill: true`, all in 2026-12-14.

## Reading this at 2am

1. Grep `!` for everything risky.
2. Grep a `tid` for everything one task touched.
3. A live claim with no event means an agent died mid-flight.
4. An event with no claim means an agent skipped the lock — see `t:seed-audit`.
5. Trust the watermark, not the generation time.

## What this file got wrong before

The 00:33Z version counted 7 events where there were 20, listed the rename as
awaiting Sire after it had already landed, and named no watermark. It was a
hand-kept summary pretending to be generated. The counts above were derived by
reading both log files line by line, not carried over.
