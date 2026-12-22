# Phase 8: Clock, threads, tablebases, robustness

The engine thinks well. Now it should use everything it is given: all of its
time, all of the processor, and perfect knowledge of small endgames. And it must
keep working when the program on the other side misbehaves.

[Back to the plan](../PLAN.md)

## 8.1 A clock that thinks

**Problem.** The time manager of 2.9 gives every move the same care. A forced
recapture needs none; a sudden problem needs a lot.

**Idea.** Stretch or shrink the soft limit after each depth, from signs you already
have:

- the best move has not changed for several depths: spend less;
- the score is falling: spend more, there may be something better;
- nearly all the work went into the best move: the others are clearly worse, spend
  less;
- only one legal move: answer at once.

**Decide.** Combine the signs by multiplying factors or by adding? Keep the hard
limit untouched, whatever they say.

**Test** at the control you care about, and at a different one too. Clock ideas
that win at 3 seconds can lose at 3 minutes. Look at the clock at the end of games:
time left over is strength not used.

**Pitfalls.** Repeating controls (40 moves in some minutes) and sudden death without
increment behave differently. Test both for losses on time.

## 8.2 Pondering

Think on the opponent's time, assuming they play the move you expect. If they do
(`ponderhit`), you are already deep; if not, start again. It is mostly protocol
work: the search must run without a clock and *then* be given one.

It rarely matters for rating lists, but people like it. Fine to do last.

## 8.3 Many threads

**Problem.** Computers have many cores. Alpha-beta is stubbornly sequential: each
result decides what can be skipped next.

**Idea (Lazy SMP).** Let all threads search the same position independently, sharing
only the transposition table. They drift apart by themselves, and each finds the
others' results in the table. It sounds too simple to work. It works very well.

**The obstacle.** In the usual Python only one thread computes at a time, so two searching
threads are no faster than one. Two ways around it:

- *Several processes* that share a block of memory for the table
  (`multiprocessing.shared_memory`). Works everywhere. The table must be raw bytes, not
  Python objects, and stopping all processes cleanly takes care.
- *Free-threaded Python*, a separate version without that limit. Simpler code, but check
  first how much slower a single thread is in it, and whether your packages and your
  compiler support it.

**The table without locks.** Two searchers can write the same entry at once, and a
reader could see half of each. A common answer is to store the key combined with the
data, so a mixed entry fails its own check.

**Decide.**
- Who has the final word: always the first thread, or a vote weighted by depth and
  score?
- Is it worth it at all? This is the most difficult step in Python and can be left out
  without harm.

**Measure two things**: positions per second with 1, 2, 4, 8 threads, and Elo. The
second grows more slowly.

**Pitfalls.** With several threads, results are no longer repeatable. Bench stays
single-threaded, and one thread must play exactly as before.

**Done when** four threads clearly beat one, and thousands of games end without a
crash.

## 8.4 Endgame tablebases

**Problem.** With few pieces, the exact result of every position is known and can be
downloaded (*Syzygy* tables: all positions with up to five, six or seven pieces).

**Two uses.** *In the search*, when few enough pieces are left, ask for win, draw or
loss and stop there. *At the root*, choose a move that really makes progress towards
the win and does not just keep it.

**Options.**
- Use an existing prober. `python-chess` has one, which 3.3.3 uses. *Fathom* is a small C
  library that many engines include.
- Write your own from the description of the format. Weeks of intricate work, and
  little of it is chess.

"I write the whole engine" meets a real choice here. A library that reads a public
file format is widely accepted as not making an engine less original, and your
README should name it. This one is yours; put it in the decision log.

**Pitfalls.** The fifty-move rule can turn a won ending into a draw, and the tables
know the difference. File access is slow, so do not ask at every position near the
leaves. 3.3.3 even opens the files again for every position it evaluates; open them once.
Everything must work when the files are missing.

**Done when** the engine wins difficult known endings (bishop and knight, queen
against rook) with tables, and plays normally without them.

## 8.5 Never crash, never forfeit

A crash costs as much as a blunder and is easier to fix. Attack your own engine
with a script:

- nonsense commands, half commands, empty lines, very long lines;
- impossible FENs; a position with no legal move; 300-move games;
- options changed during a search; the hash size changed again and again;
- thousands of very fast games, looking only at faults.

**Decide.** What should happen on an internal error? An engine that stops with a
clear message in debug mode, and still plays *some* legal move in release, is a
reasonable goal. Hiding errors completely is not: you want to hear about them.

**Done when** a night of games at a very fast control has no loss on time, no
illegal move and no crash.

## 8.6 Checkpoint at long time and four threads

Everything so far was tested in fast games on one thread. Now play the ladder at a
long control, and once with four threads. Usually the picture is similar. If a
rival does much better there, you have found the next thing to understand.

[Next: speed and release](09-speed-and-release.md)
