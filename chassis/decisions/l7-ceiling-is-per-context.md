# L7 — the write ceiling belongs to the context, not to the API

status: active
stratum: evolution
node: evo:l7-ceiling-is-per-context
why: intent:constraint-append-only
date: 2026-12-30
stamped_by: phone:casey:ledger-split

## Context

On 2026-12-30 phone:casey truncated four writes between 3.0 and 4.5 KB, two of
them returning a real commit SHA while HEAD never moved. The same session
delegated the same class of write to a fresh child context and 6335 B landed
complete, twice.

## Lesson

The ceiling is the remaining output budget of the context doing the write, so
lowering max_bytes_per_write treats the symptom. Observed outcomes at roughly
6.3 KB from a fresh context: complete, complete, truncated. The ceiling is soft
and probabilistic, which is why read-back of the TAIL is the control and the byte
count is not. A complete file at the wrong length and a truncated file at the
right length are indistinguishable by size alone.

## Generalisation

Any protocol whose safety rule is "keep writes under N bytes" will eventually
fail, because N is not a property of the API. The durable control is verification
after the write, and the durable fix is a file shape that never needs a large
write. L5 and D6 are that fix.
