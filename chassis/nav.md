# nav — hub-ledger

**What this is.** The black box for a GitHub account shared by several agents. It
records who touched which repo, when, and how to undo it. Agents only; human commits
appear as observations.

**Two registers.** `agents/<name>.yaml` is the **claim** — present tense, a lock,
written before work. `events/<date>/<agent>.log` is the **record** — past tense,
append-only, one line per task, written after.

**What matters right now.** The repo is still named `hub-work`. The rename to
`hub-ledger` is blocked on Sire: no repo-update route exists from the phone. Every
reference in the other hub repos already says `hub-ledger`, so the name is the only
thing lagging.

**Where the bodies are.** `RECENT.md` for the last 48h. Grep `!` for destructive
actions. Grep a `tid` for everything one task touched. A live claim with no matching
event means an agent died mid-task — that is the signal, not a gap.

**Authority.** Any agent writes only its own two files. Nothing here needs a pull
request; direct-to-main is permitted for hub ledgers by Sire's decision on
2026-12-14.

Spec: `hub-chassis`. Rules: `hub-conventions`. Index: `hub-registry`.
