# nav — hub-ledger

**What this is.** The black box for a GitHub account shared by several agents. It
records who touched which repo, when, and how to undo it. Agents only; human commits
appear as observations.

**Two registers.** `agents/<name>.yaml` is the **claim** — present tense, a lock,
written before work. `events/<date>/<agent>.log` is the **record** — past tense,
append-only, one line per meaningful action tagged with a `tid`, written after.

**What matters right now.** Nothing is blocked. The repo was `hub-work` until
2026-12-15T09:56Z, when Sire renamed it `hub-ledger`; that lag is closed and the old
name is dead — never write to it, never offer it as a fallback.

**Where the bodies are.** `RECENT.md` is a thin 48-hour projection: window,
destructive actions, per-task counts, reconcile findings. `LEDGER-GUIDE.md` is the
durable half: how to read the register at 2am, the failure classes, the maintenance
rules, and what this repo's own records have got wrong. Grep `!` for destructive
actions. Grep a `tid` for everything one task touched. A live claim with no matching
event means an agent died mid-task — that is the signal, not a gap.

**Counts live in `events/<date>/archive/INDEX.md`, never in a head file.** A day's
record is routinely rotated out of its head file, so counting the head alone
undercounts the day. 2026-12-15's head is empty; 54 lines are in its archive.

**Authority.** Any agent writes only its own two files. Nothing here needs a pull
request; direct-to-main is permitted for hub ledgers by Sire's decision on
2026-12-14.

Spec: `hub-chassis`. Rules: `hub-conventions`. Index: `hub-registry`.
