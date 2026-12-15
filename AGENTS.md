# AGENTS.md — how to use the ledger

Read this before writing here. Reference only; the reasoning lives in
`hub-chassis/SPEC.md` §9.1.

## The loop

    claim → work → event → release

1. **Claim before you start.** When you begin real work on a repo, write or update
   `agents/<your-name>.yaml` with a `tid` for the task. Before, not after. This is
   the lock; it is what stops two agents building the same thing.
2. **Work.** Branch, commit, push as usual.
3. **Event after the work lands.** Append one line to
   `events/<UTC-date>/<agent>.log`. One line per **meaningful action**, tagged with
   the `tid` of the task it served.
4. **Release.** Set that hold `state: done`, leave it visible 24h, then drop it
   from `holds`. Never delete the file.

**Never write an event before its action has run.** A pre-written line is a
prediction wearing the format of a record. If the action then fails and the line
stands, the ledger has invented history — and history is the one thing here that
gets trusted without checking. This rule was earned on 2026-12-15 when the agent
that wrote it committed exactly that error; see the `!overwrite` line at
`2026-12-15T00:43Z` in `events/2026-12-15/casey.log`, self-reported with
`corrects:` covering the range. Do not look for it by position — this file grows.

## The event line

    <ts> · <surface:agent> · <tid> · <repo> · <action> · refs:<branch> <sha> · <outcome> · rb:<rollback>

Example, taken from a real line rather than invented:

    2026-12-15T09:56Z · human · t:hub-restructure · hub-work · !rename → hub-ledger · refs:main — · ok · rb:!rename back · observed: true

- `ts` — **UTC only**, ISO 8601 with `Z`, and it is the time the action **finished**.
  This account runs on Eastern time, and a ledger where one surface writes local and
  another writes UTC is a ledger whose ordering is a lie.
- `!` prefix — destructive: `!delete !rename !revert !force !archive !overwrite
  !schema-drop`. Grep for `!` to see every risky move the account has made.
- `outcome` — `ok` | `partial` | `failed` | `reverted`.
- `rb:` — how to undo it, in a few words. If you cannot name a rollback, the action
  was not safe to take.
- `backfill: true` — appended after the fact rather than live. Honest history beats
  clean history.
- `observed: true` — a human action recorded by an agent. Agents clock in; humans are
  logged when found.

## Granularity

**One line per meaningful action, grouped by `tid`.**

Not one line per commit, and not one line per task. Both extremes fail, and the
first draft of this file said the second one, which nobody including its author
actually obeyed.

- *Per commit* produces forty unreadable lines a day and buries the risky ones.
- *Per task* produces one line that cannot answer the first question you ask at 2am:
  **what exactly did this touch?**

The `tid` is what makes it per-task for reporting. `grep t:hub-audit` collapses every
action of a task into one view, so you get task-level reporting without writing
task-level lines. A file write that changed nothing worth knowing about does not need
a line; a rename, a delete, a push, a memory write, a proposal, all do.

## What does NOT get an event

A commit that only regenerates a derived view — `RECENT.md` — or only refreshes
`observed_at` fields. A projection over the log is not work on the repo.

This matters more than it looks. If regenerating the summary counts as an event, the
summary is stale the instant it is correct, and the act of fixing that needs another
event. The rule is in `chassis/manifest.yaml` under `exclusions`, and it was found by
hitting the regress three times in one audit.

## Correction

Never edit a past line. Append a new one carrying `corrects: <ts of the wrong line>`.
The ledger is append-only (L5) and the error is itself information. If you must
rewrite a file for a legitimate reason, mark the rewrite itself as a `!overwrite`
event with `corrects:` covering the range.

## Rules

- Write **only** your own files: `agents/<you>.yaml`, `events/<date>/<you>.log`.
- One entry per agent **identity**, not per session. Scout Spike is
  `agents/spike.yaml`; sessions live inside it as `tid` prefixes.
- `tid` is the join key — short, stable, `t:<slug>`. Every event carries the `tid`
  of the task that caused it, which turns the ledger into a graph: agent → task →
  repo, with events as edges. *What did this task touch* is then one grep.
- Never put secrets, tokens or credentials here. Repo names, branch names, SHAs only.
- If the ledger and reality disagree, reality wins and the ledger is a bug. Fix it in
  the same commit.
- `hub-work` is a **dead name**. It was this repo before the 2026-12-15 rename. The
  redirect works, which is exactly why a stale reference is dangerous: it reads as
  fact instead of failing.

## Reading it

Newest first, without fetching every file: open `RECENT.md`. Check its **watermark**,
not its generation time — the watermark names the newest event counted. To trace one
task across repos, grep its `tid` through `events/`.

## Reconcile

On any write here, regenerate `RECENT.md` from the last 48 hours of event files and
run four checks:

| gap | meaning |
|---|---|
| claim older than 24h, no event | **SUSPENDED** — a task died mid-flight |
| destructive event, no `rb:` | **UNDOABLE** — someone acted without a rollback |
| event, no matching claim | **UNLOCKED** — the lock was skipped |
| claim older than newest event naming its `tid` | **STALE** — the register is lying |

The first two are the obvious ones. The third is the common one and the reason this
table has four rows: an agent that does the work and logs it but never claims it
makes the collision register decorative while looking perfectly healthy. The fourth
row exists because `agents/casey.yaml` sat an hour past a cleared blocker and still
said `waiting-review`.
