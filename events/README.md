# events/ — the record

Append-only. One file per agent per UTC day: `events/<YYYY-MM-DD>/<agent>.log`.

The line format and the rules for writing it live in `../AGENTS.md`. They are not
restated here; a second copy is a second home and it will drift (L1).

## Directory rules

- Date is **UTC**, formatted `2026-12-15`. Not local, not `12/15`.
- File name is the agent identity, lowercase, **without** the surface — the surface
  lives in each line's actor stamp, because one identity can act from two surfaces.
- Append only. Never rewrite a file. Never delete one.
- Rotate a finished month to `events/archive/<YYYY-MM>/` on the first write of the
  next quarter.

## Why per-agent and not one shared daily file

Two agents appending to one file in one repo conflict on every write, and resolving
that needs a lock, which git does not have. Per-agent files make collision
structurally impossible, which is the only property a ledger needs in order to
survive being written by several minds at once.

## Why date-first and not agent-first

Debugging asks *what happened on the 15th*. Reporting asks *what did Spike do*.
The first question is urgent and the second is routine, so the directory serves the
urgent one. `grep -r "spike" events/` answers the routine one in a millisecond.
