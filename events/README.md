# events/ — the record

Append-only. One file per agent per UTC day: `events/<YYYY-MM-DD>/<agent>.log`.

The line format and the rules for writing it live in `../AGENTS.md`. They are not
restated here; a second copy is a second home and it will drift (L1).

## Directory rules

- Date is **UTC**, formatted `2026-12-15`. Not local, not `12/15`.
- File name is the agent identity, lowercase, **without** the surface — the surface
  lives in each line's actor stamp, because one identity can act from two surfaces.
- Append only. Never rewrite a file. Never delete one.

## Rotation, and why the header must not count itself

There is no append on this API, so every append is a whole-file rewrite. A register
past the safe rewrite size (~6KB sent, ~8KB on disk) can only be extended
destructively, which is the act its own header forbids. Hence rotation:

- Move whole segments to `events/<date>/archive/<agent>-NN.log`, content unchanged.
- Log the move as `!archive` with `rb:delete-file`.
- The head file keeps a pointer line naming the segments that precede it.

**A segment header states its own range and never the total.** `of N` was removed
from the template on 2026-12-15: four segments each declared "of 3" because the
count was true when written and immutable afterwards. Fixing it would have meant
four destructive rewrites of an append-only register to correct a comment that the
next rotation rewrites anyway. The authoritative count lives in `INDEX.md` beside
the archive, which is a derived file and therefore cheap to regenerate.

A stale derived value inside an immutable record is a schema bug. Close it where it
is generated, not in the history.

## Why per-agent and not one shared daily file

Two agents appending to one file in one repo conflict on every write, and resolving
that needs a lock, which git does not have. Per-agent files make collision
structurally impossible, which is the only property a ledger needs in order to
survive being written by several minds at once.

## Why date-first and not agent-first

Debugging asks *what happened on the 15th*. Reporting asks *what did Spike do*.
The first question is urgent and the second is routine, so the directory serves the
urgent one. `grep -r "spike" events/` answers the routine one in a millisecond.

## Known gap

`2026-12-14/casey.log` holds 5 lines, 5 flagged `backfill: true`. They describe work
done before this register existed. Honest history beats clean history.
