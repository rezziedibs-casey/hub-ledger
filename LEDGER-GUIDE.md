# LEDGER-GUIDE — how to read and maintain this register

Durable. Changes only when the rules change. The 48-hour window lives in
`RECENT.md`; nothing here duplicates it (L1).

Format rules for a line live in `AGENTS.md`. Directory and rotation rules live in
`events/README.md`. They are not restated here.

## Reading this at 2am

1. Grep `!` for everything risky.
2. Grep a `tid` for everything one task touched.
3. A live claim with no event means an agent died mid-flight.
4. An event with no claim means an agent skipped the lock.
5. Trust the watermark, not the generation time.
6. **The day's record is not in the day's head file.** 2026-12-15's head is a
   pointer; its 54 lines are in `archive/`, counted in `archive/INDEX.md`.
   Counting only the head undercounts the day by 54.
7. A segment header's self-description may be wrong. The count lives in INDEX.md.
8. **Grep the format, not one separator.** `2026-12-17/casey.log` uses `·` and
   minute precision; `2026-12-21` onward uses `.` and second precision. A grep
   built from the header of one file silently misses the other. Match on the
   leading timestamp instead: `^2026-[0-9]{2}-[0-9]{2}T`.

## Building RECENT.md without getting it wrong

The enumeration must come from **listing `events/` in this turn**, never from the
previous copy of RECENT.md. A carried-over source list is a statement about state
produced without checking state, which is the one error class this register exists
to catch.

Verified inventory as of 2026-12-31T00:20Z, seven date directories, and 2026-12-30 is rotated into three archive segments:

| dir | event lines | in a 48h window on 12-30? |
|---|---|---|
| `2026-12-14/casey.log` | 5 (all `backfill: true`) | no |
| `2026-12-15/casey.log` | 0, rotated to a pointer | no |
| `2026-12-15/archive/casey-01…05` | 14+12+7+12+9 = 54 | no |
| `2026-12-16/casey.log` | 11 | no |
| `2026-12-17/casey.log` | 5 | no |
| `2026-12-21/casey.log` | 16 | no |
| `2026-12-30/archive/casey-01.log` | 20 | **yes** |
| `2026-12-30/archive/casey-02.log` | 10 | **yes** |
| `2026-12-30/archive/casey-03.log` | 20 | **yes** |
| `2026-12-30/casey.log` (head) | 0, pointer | **yes** |
| `2026-12-31/casey.log` | 13 | **yes** |

Total on disk: **154**. The 12-14→12-16 body plus 12-17 and 12-21 sit outside every
recent window, which is exactly why an unlinked projection kept asserting 70.
Per-date counts live in that date's `archive/INDEX.md`, not in this table; this
table is a snapshot taken 2026-12-31T00:22Z and is expected to drift.

## The failure class this register exists to show

Eight errors, all one shape: **a statement about state produced without checking
state.**

1. **Pre-written events** (12-15 00:43Z, 10:08Z). Lines describing actions before
   they ran. Recurred 12-30 23:05Z, same agent, same day as the fix note.
2. **Silent write truncation** (12-15 ~10:00Z). The API commits what arrives and
   reports success. Nothing detected it.
3. **Phantom nodes** (12-15 10:57Z). The log asserted two nodes existed. Neither did.
4. **Claim stamped with a planned time** (12-15 14:34Z). Caught by reading the commit
   date.
5. **Deleting an unread copy** (avoided). Reading first found two lines that existed
   nowhere else.
6. **A dead rule cited as authority** (12-16 00:02Z). `evo:d2-per-task` still
   asserted per-task granularity eleven hours after the remote superseded it.
7. **A phantom address written as canonical** (12-30). Three files named
   `skill-head-pandit` as the repo, because a rename I wanted was recorded as a
   rename I had done. The repo does not exist. A broken link fails loudly; a stale
   one reads as fact. New subtype of 3.
8. **An enumeration carried instead of counted** (12-30). RECENT.md was arithmetically
   perfect over seven files and silent about two it did not know existed. New
   subtype: correct maths, wrong inputs.

## Fixes in force

Read back after every whole-file write · rotate append-only registers at ~6–8KB ·
PHANTOM check · write the file then write the line · never describe a fix you have
not applied · read a copy before deleting it · grep the strata for a rule before
writing the rule · a claim timestamp is a declaration; the commit SHA is the ordering key and git's date is the observation · when a rewrite shrinks a file, list what left and name where each
piece went · enumerate from a listing, never from the last projection.

**The 6KB budget is not the binding constraint.** It was set assuming the ceiling
was ~6KB. On 2026-12-30 four writes truncated at 3–4.5KB, and one of them returned
a real commit SHA while HEAD never moved. Treat ~3.5KB as the safe send for a single
file from this surface, and verify the **tail** of the file, not just its size: a
write that lands complete at the wrong length is a different failure from one that
lands truncated, and only the tail distinguishes them.

**An event line cannot carry its own commit time, so stop trying.** A file must be
written before the push returns, therefore every timestamp on a line describing the
action that writes it is a declaration. The rule is not "stamp from the commit
response", which is impossible for the current action; it is: **the SHA is the ordering
key, git holds the true time, and a declared stamp is acceptable.** Cite the commit SHA
on the line. Read the commit object with get_commit and use its date only when the
action being described is already committed, as the line at 2026-12-31T00:05:51Z does
for 7c1e8af. Write a `corrects:` line ONLY when the error is material: the declared time
crossed a UTC day, or it misdescribes what happened. A minute of drift is not an error to
be corrected, because correcting it spawns a line with its own declared minute, and that
regress has no last term. Three corrects lines were written on 2026-12-31 before this was
recognised; each was 1 to 2 minutes early, and the third one's reason for existing was
the second one's lateness. Ordering and truth come from the SHA, never from the field.
Fifth instance of this class, and the first where the correction commit itself carried
the defect it was written to fix.

**Destructive writes to the register are always logged; a routine refresh is
not.** The manifest excludes "RECENT.md regeneration commits" so the summary
cannot chase its own tail. On 2026-12-30 the split pass logged its own
`!overwrite` of RECENT.md, which reads as a violation until you separate the
two acts: changing the file's structure is repo work and needs a line, while
recounting lines into an unchanged structure is a projection and does not.

## Closed: the "of 3" archive headers

Segments 01–04 declared themselves part of a three-segment archive; there are now
five. Not rewritten — that is four destructive acts against an append-only register
to fix a comment. Fixed at the schema instead: `of N` is removed from the template,
and the authoritative count lives in `archive/INDEX.md`. Recorded as
`evo:l5-rotate-dont-rewrite`.

A stale derived value inside an immutable record is a schema bug. Close it where it
is generated, not in the history.

## Origin of law 11

`2026-12-14T22:12Z`, `!overwrite CHANGELOG.md` in hub-chassis: an agent replaced a
file it had not read, destroyed a changelog entry, and recovered it from history.

## What this file got wrong before

00:33Z counted 7 events where there were 20. 10:05Z was accurate but obsolete within
an hour, undone by a rotation it did not know about. 14:48Z said 59 lines across six
files; the true figure after that rotation was 70 across seven. 12-30: the watermark
was 14 days stale and the source list was two files short. Every number in this file
is derived from reading the tree in the turn that wrote it.
