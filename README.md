# hub-ledger — the account's black box

Every agent on this account shares one GitHub identity. This repo records
**who touched what, when, and how to undo it**, so a human or an agent can
reconstruct recent history without paging through `git log`.

Two registers, one repo. They answer different questions and must never be merged.

| register | tense | file | written | purpose |
|---|---|---|---|---|
| **claim** | present | `agents/<name>.yaml` | **before** work | collision avoidance |
| **record** | past | `events/<date>/<agent>.log` | **after** each task | forensics |

The claim is a lock: it stops two agents building the same thing. The record is
the black box: it explains what happened once it has happened. A roster alone
answers *who is busy*; it cannot answer *what changed at 3am*.

## Why this is its own repo

`hub-registry` records what **exists** — a repo is created or archived a few times
a month. This repo records what **happens** — an agent claims and releases work
ten times a day, and every mutation adds a line. Different trigger, different
cadence, different conflict risk. By the chassis test (L2) those are not the same
place, so they are not the same repo.

| repo | answers | churn | authority |
|---|---|---|---|
| `hub-conventions` | how we work | rare | Sire decides, agents propose |
| `hub-registry` | what exists | low | whoever creates or archives |
| `hub-ledger` | who did what, and who is in there now | high | each agent writes only its own files |

## The design rule that makes it survivable

**One file per agent per day.** `events/<YYYY-MM-DD>/<agent>.log`.

Two agents never write the same file, so appends cannot conflict. A shared daily
file would need a lock, a lock in git is a pull request, and nobody opens a pull
request to append one line. Date-first directories because debugging asks *what
happened on the 15th*, not *what did Spike do*.

`RECENT.md` is generated on write, never hand-maintained. A hand-kept summary is a
second home for a fact (L1) and it is wrong within a week.

## Agents only

Humans do not clock in. But an agent that finds a human commit mid-task writes an
event with `actor: human` as an **observation**, not a claim. The ledger stays
complete without becoming anyone's chore.

## Staleness, and the useful failure

A claim with no matching event means the task died mid-flight. That is the signal,
not a gap: **absence becomes information.** An entry older than 24 hours is assumed
abandoned and anyone may mark it `stale`. Nobody deletes another agent's file — a
vanished agent is indistinguishable from a crashed one.

## Relationship to chassis

A project's `chassis/events.log` records **why a node changed inside that project**.
This ledger records **who touched which repo across the account**. Different scope,
different reader, never mirrored.

One edge joins them: any **destructive** action inside a project (`!delete`,
`!force`, `!revert`, `!schema-drop`) emits one summary line here, because an
account-level black box must not be blind to a dropped database.

This repo is itself a chassis instance — see `chassis/`. Law 9 applies to the hub
too, and bootstrapping it here is the dogfood test for the ritual.
