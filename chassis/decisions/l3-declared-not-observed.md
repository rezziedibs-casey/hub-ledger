# L3 — a timestamp written before its action is a declaration, not an observation

status: active
stratum: evolution
node: evo:l3-declared-not-observed
why: intent:constraint-append-only
date: 2026-12-15
stamped_by: phone:casey:t:chassis-close

## Context

Four times on 2026-12-15 an agent stamped a time it had planned rather than one it
had seen, including a claim file stamped 23:59Z that committed at 00:01Z, which
crossed a UTC day boundary and put the record in the wrong directory.

## Lesson

The claim register cannot be fixed by stamping it after the fact, because writing
it late is precisely the bug. So the schema admits it: an `updated` field on a
claim is a DECLARATION time, and the only observed time is the commit date. Read
the commit, not the field. Anything that must be ordered in time gets its
timestamp from the response, never from the draft.

## Recurrence, and the limit of the rule

Recurred on 2026-12-31 three times in eleven minutes, once caught by a child
context rather than by the author. An attempted repair, "stamp from the commit
response", turned out to be unsatisfiable: a file must be written before the push
returns, so a line can never carry its own commit time. That is why the rule is now
that the SHA is the ordering key, git holds the true time, a declared stamp is
acceptable, and `corrects:` is reserved for material error only. Same move as
manifest:exclusions closed the regeneration regress: fix the rule that could not be
obeyed rather than the agent that could not obey it.
