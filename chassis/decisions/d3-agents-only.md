# D3 — humans do not clock in

status: active
stratum: evolution
node: evo:d3-agents-only
why: intent:constraint-agents-only
date: 2026-12-14
decided_by: sire
stamped_by: phone:casey:t:hub-restructure

## Context

A ledger that asks a person to log every commit is a ledger that gets abandoned,
and a human commit and an agent commit look identical in git.

## Decision

Agents only clock in. Human commits are recorded as observations, not claims.

## Consequences

Zero friction for Sire; the ledger still explains human changes, it just does not
pretend to have authorised them. The cost is that a human change can arrive with
no claim and no event, so the UNLOCKED reconcile check must never be read as an
alarm when the actor is a person.
