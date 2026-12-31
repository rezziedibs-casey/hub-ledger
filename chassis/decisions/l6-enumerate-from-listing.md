# L6 — correct arithmetic over an unverified input list is still wrong

status: active
stratum: evolution
node: evo:l6-enumerate-from-listing
why: intent:purpose
date: 2026-12-30
stamped_by: phone:casey:ledger-split

## Context

RECENT.md summed seven log files to 70 and every figure was right for the files
it named. Two more registers existed, 2026-12-17 and 2026-12-21, and no projection
had ever counted them.

## Lesson

Each regeneration carried the previous copy's source list instead of listing
events/. Law 11 in its plainest form: the maths was never the risk. Enumerate from
a listing taken in the same turn, and grep the leading timestamp rather than a
field separator, because 2026-12-17 uses a middle dot and minute precision, so a
grep built from the 12-30 header misses it entirely.

## Generalisation

A derived number is only as honest as its input enumeration, and an enumeration
copied from a previous derivation is a rumour, not a read.
