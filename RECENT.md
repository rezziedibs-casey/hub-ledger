# RECENT — last 48 hours

> Generated file. Do not hand-edit. Regenerate on any write to `events/`.

Generated: 2026-12-15T09:58Z · by phone:casey · from `events/2026-12-14/` + `events/2026-12-15/`
**Covers events through 2026-12-15T09:57Z.** The line that records this file's own
regeneration is deliberately outside that watermark — a generated file cannot
contain its own generation event. Read the watermark, not the timestamp, to know
how stale this is.

## Destructive actions (grep `!`)

| ts | actor | repo | action | outcome | rollback |
|---|---|---|---|---|---|
| 2026-12-14T22:12Z | phone:casey | hub-chassis | `!overwrite` CHANGELOG.md | reverted | `revert 10ff7f3` |
| 2026-12-15T00:32Z | phone:casey | hub-work | `!rename` (attempted) | partial — no phone route | superseded below |
| 2026-12-15T00:43Z | phone:casey | hub-ledger | `!overwrite` events/2026-12-15/casey.log | ok, self-reported | `revert` |
| 2026-12-15T08:20Z | phone:casey | hub-conventions | `!overwrite` SEED.md | ok | `revert cf4326e` |
| 2026-12-15T09:56Z | **human** | hub-work | `!rename` → hub-ledger | ok | `!rename` back |
| 2026-12-15T09:56Z | phone:casey | hub-conventions | `!overwrite` SEED.md | ok | `revert f194b9c` |

The 22:12Z line is the origin of law 11. An agent replaced a file it had not read,
destroyed a changelog entry, and recovered it from history.

## Reconcile findings

| check | result |
|---|---|
| claim older than 24h with no event | **none** |
| destructive event with no rollback named | **none** |
| event with no matching claim | **`t:seed-audit`** — two events at 08:20Z and 08:22Z, never claimed |
| RECENT.md no older than newest event | satisfiable only via the watermark above |

`t:seed-audit` is the inverse failure mode: work recorded without a claim. The
claim register only prevents collisions if agents actually write to it, so an
unclaimed task means the lock is decorative and only the black box is working.
Either claim retroactively or accept that claims are advisory for read-mostly work.

## By task

| tid | repos touched | events | state |
|---|---|---|---|
| `t:chassis-v2` | hub-chassis | 2 | done |
| `t:hub-restructure` | hub-work→hub-ledger, hub-registry, hub-conventions, hub-chassis, workspace, memory | 16 | done |
| `t:seed-audit` | hub-conventions, workspace | 2 | **unclaimed** |
| `t:hub-audit` | hub-ledger, hub-conventions, hub-registry | 7 | active |

27 events total, 5 flagged `backfill: true` (all of 2026-12-14).

## Reading this at 2am

1. Grep `!` for everything risky.
2. Grep a `tid` for everything one task touched.
3. A live claim with no event means an agent died mid-flight.
4. An event with no claim means an agent skipped the lock — see `t:seed-audit`.
5. Trust the watermark, not the generation time.
