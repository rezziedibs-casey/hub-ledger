# hub-ledger — nav

Who touched which repo, and who is busy now. Account-level, not project-level.

Two registers, never merged:

- `agents/<name>.yaml` — CLAIM. Present tense, mutable, written BEFORE work.
- `events/<date>/<agent>.log` — RECORD. Past tense, append-only, one line per
  meaningful ACTION, tagged with the task id. UTC. Leading `!` = destructive.

`RECENT.md` is a thin 48-hour projection, regenerated cheaply. The durable
narrative — failure classes, rules in force, how to read this repo at 2am — is in
`LEDGER-GUIDE.md`. Two files, two cadences, one home each.

Chassis: `chassis/manifest.yaml` for strata and authority. Decisions and lessons
are indexed in `chassis/strata/evolution.yaml` and written in full in
`chassis/decisions/`. Where the chassis cost time it should not have is in
`chassis/friction.log`.

Three things that will bite you:

1. hub-work is a dead name. Renamed hub-ledger 2026-12-15. Never write to it.
2. An event line cannot carry its own commit time. Cite the SHA; git holds the
   time. If the observed date crosses a UTC day, the line belongs in that day.
3. Clock in when you DECIDE to act, not when you first write. Four recurrences of
   the skipped lock all came from reads not feeling like work starting.
