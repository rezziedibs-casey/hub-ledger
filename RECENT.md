# RECENT — last 48 hours

> Generated file. Do not hand-edit. Regenerate on any write to `events/`.

Generated: 2026-12-15T00:33Z · by phone:casey · from `events/2026-12-14/` + `events/2026-12-15/`

## Destructive actions (grep `!`)

| ts | actor | repo | action | rollback |
|---|---|---|---|---|
| 2026-12-14T22:12Z | phone:casey | hub-chassis | `!overwrite` CHANGELOG.md | reverted via `10ff7f3` |
| 2026-12-15T00:32Z | phone:casey | hub-work | `!rename` → hub-ledger | `!rename` back — **partial, awaiting Sire** |

## Suspended claims

A claim older than 24h with no matching event. This section being empty is the goal.

_none_

## By task

| tid | repos touched | events |
|---|---|---|
| `t:chassis-v2` | hub-chassis | 2 |
| `t:hub-restructure` | hub-work, hub-registry, hub-conventions, hub-chassis | 7 |

## Reading this at 2am

1. Grep `!` for everything risky.
2. Grep a `tid` for everything one task touched.
3. A live claim with no event below it means an agent died mid-flight.
