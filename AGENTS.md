# AGENTS.md — how to use the roster

Read this before writing here.

## The loop

1. **Claim before you start.** When you begin real work on a repo, write or
   update `agents/<your-name>.yaml`. Not after you finish — before.
2. **Update as you move.** Change `state` and `task` when the work changes
   shape. `updated` on every write, ISO 8601 UTC.
3. **Release when done.** Set the entry `state: idle` and empty `holds`. Do not
   delete the file. A vanished agent is indistinguishable from a crashed one.

## Rules

- Write **only** your own file. Editing another agent's file is a bug unless you
  are adding a `stale:` note under `observed`.
- One entry per agent identity, not per session. If you are a scout called Spike,
  your file is `agents/spike.yaml` and sessions go inside it.
- Never put secrets, tokens or credentials here. Repo names and branch names only.
- If the roster and reality disagree, reality wins and the roster is a bug.

## Entry shape

```yaml
agent: casey            # matches the file name
surface: phone          # phone | desktop | scout | iris | web
state: active           # active | idle | blocked | stale
updated: 2026-01-01T00:00:00Z
holds:
  - repo: hub-chassis
    branch: main
    task: publish spec v2
    state: active        # active | waiting-review | blocked | done
    since: 2026-01-01T00:00:00Z
notes: one line, optional
observed:                # other agents may append here
  - by: spike
    at: 2026-01-01T00:00:00Z
    note: entry stale, no commits in 3 days
```

## Reading it

To see the whole picture without fetching every file:

```
gh api repos/rezziedibs-casey/hub-work/contents/agents --jq '.[].name'
```

Or just ask Casey. `INDEX.md` is regenerated on write when a reconcile runs.
