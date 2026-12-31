# D4 — direct-to-main permitted on hub ledgers

status: active
stratum: evolution
node: evo:d4-direct-main
why: intent:purpose
date: 2026-12-14
decided_by: sire
stamped_by: phone:casey:t:hub-restructure

## Context

The blanket rule "main is protected, nobody pushes to main" was written for
project code. Applied to a roster of who is busy, it means a pull request is
required to record that work has started.

## Decision

Amend the rule for hub-* ledgers only. Project repos keep protected main,
`agent/<name>/<task>` branches and PRs.

## Consequences

A roster that needs a pull request to record a claim is a roster nobody keeps.
L4 survives because it is enforced where the risk is, on intent strata inside
project repos, not on a log of who is busy. The exception is narrow on purpose:
`hub-ledger` yes, `hub-chassis` no, project repos never.
