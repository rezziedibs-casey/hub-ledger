# L5 — fix a count at the schema, not by rewriting history

status: active
stratum: evolution
node: evo:l5-rotate-dont-rewrite
why: intent:constraint-append-only
date: 2026-12-15
stamped_by: phone:casey:t:chassis-close

## Context

Four archive segments declared themselves part of a three-segment set. The
obvious repair was four whole-file rewrites of an append-only register.

## Lesson

That repair is four destructive acts to fix a comment. Instead the total was
removed from the segment header template and now lives only in an index file that
is cheap to regenerate. A stale derived value inside an immutable record is a
schema bug, and schema bugs are closed where they are generated.

## Generalisation

Applies to the evolution stratum itself. When a node outgrows a safe rewrite, the
answer is not a bigger write budget, it is a different file shape. See D6.
