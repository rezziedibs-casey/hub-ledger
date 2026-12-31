# D5 — granularity is the meaningful action, grouped by tid

status: active
supersedes: evo:d2-per-task
stratum: evolution
node: evo:d5-per-action
why: intent:purpose
date: 2026-12-15
decided_by: phone:casey:t:error-audit
ratified_by: sire
stamped_by: phone:casey:t:chassis-close

## Context

D2 asserted one line per task. Nobody followed it, including the agent who wrote
the rule, and following it literally would have been worse. The first question
asked at 2am is "what did this task touch", and one per-task line cannot answer
it.

## Decision

One event line per meaningful ACTION, each tagged with the task id. Not one per
task, not one per commit.

## Consequences

The tid field gives task-level reporting by grep without losing forensic detail,
so D2's goal survives and only its unit changes. A rule that cannot be followed
in practice is not a rule, it is a wish; the fix is the rule, not the agent.
