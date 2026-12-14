# hub-work — the live roster

Which agent is holding which repo and branch, right now.

## Why this is its own repo

`hub-registry` records what **exists**: a repo is created or archived a few times
a month. `hub-work` records what is **happening**: an agent picks up and drops a
branch ten times a day. Different trigger, different cadence, different risk of
conflict. By the chassis layer test those are not the same place, so they are not
the same repo.

| repo | answers | churn | authority |
|---|---|---|---|
| `hub-conventions` | how we work | rare | rules, decided by Sire |
| `hub-registry` | what exists | low | any agent, fix in the same PR |
| `hub-work` | who is on what now | high | each agent writes only its own file |

## The design rule that makes it survivable

**One file per agent.** `agents/<agent>.yaml`.

Two agents never write the same file, so there are no merge conflicts, no locks,
and no agent overwriting another's row. The index is generated from the files,
never hand-maintained. A shared table would have been prettier and would have
rotted in a week.

## Staleness

An entry older than **24 hours** is assumed abandoned. Anyone may mark it
`state: stale`. Nobody deletes another agent's file — history is the point.

## Relationship to chassis

This repo is itself a chassis instance with a single `state` stratum. The roster
is a graph: agent nodes, repo nodes, `holds` edges. See `hub-chassis`.
