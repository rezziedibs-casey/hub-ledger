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
   `events/<UTC-date>/<agent>.log`. One line per **task**, not per commit.
4. **Release.** Set that hold `state: done`, leave it visible 24h, then drop it
   from `holds`. Never delete the file.

**Never write an event before its action has run.** A pre-written line is a
prediction wearing the format of a record. If the action then fails and the line
stands, the ledger has invented history — and history is the one thing here that
gets trusted without checking. This rule was earned on 2026-12-15 when the agent
that wrote it committed exactly that error; see
`events/2026-12-15/casey.log`, last line, self-reported.

## The event line

    <ts> · <surface:agent> · <tid> · <repo> · <action> · refs:<branch> <sha> · <outcome> · rb:<rollback>

Example:

    2026-12-15T00:31Z · phone:casey · t:hub-restructure · hub-ledger · !rename · refs:main cf500be · ok · rb:revert 3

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

## Granularity

Per task. Per commit produces forty lines a day nobody reads at 2am; per session
loses the boundary between two unrelated jobs. A task is the unit you actually think
in, and it is already the unit the claim file uses, so one `tid` joins them.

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

## Reading it

Newest first, without fetching every file: open `RECENT.md`. To trace one task
across repos, grep its `tid` through `events/`.

## Reconcile

On any write here, regenerate `RECENT.md` from the last 48 hours of event files and
flag any claim older than 24 hours with no matching event as `SUSPENDED`. That flag
is the point of the whole repo.
