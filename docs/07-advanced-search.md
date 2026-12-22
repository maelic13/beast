# Phase 7: Advanced search

Phase 4 gave the engine the ideas everybody uses. This phase is about using
information the search already has and throws away: what kind of move worked after
what kind of move, how wrong the evaluation was, whether one move stands alone.

Gains are smaller now, 5 to 20 Elo each instead of 50 to 100, and the ideas lean
on each other. Expect more failed tests than passed ones. That is normal at this
level, not a sign that you are doing it wrong.

[Back to the plan](../PLAN.md)

## 7.1 A better transposition table

- **Buckets.** Give each index a small group of entries that share one cache line
  (64 bytes). Reading four costs hardly more than reading one, and you can choose
  the least valuable to overwrite.
- **Age.** Entries from earlier moves of the game lose value. A small counter,
  raised at each new search, tells old from new.
- **Remember the evaluation.** It is slow to compute and never changes for a
  position. Two bytes save the work.
- **Remember "this was on the main line".** Such positions deserve more care
  later, even when met off the main line.

**Decide.** What exactly makes an entry valuable? Write one formula from depth, age
and kind, and explain it to yourself in a sentence.

**In Python.** The size of a cache line means nothing for Python objects. With a `dict`, only age and
"what to drop" remain. In compiled code with arrays of fixed-size numbers, buckets make sense
again.

## 7.2 More kinds of history

The history of 4.4 knows only "this move". Moves have context:

- **Continuation history**: how good is this move *after that previous move*? It
  learns replies and plans. Indexed by the previous piece and square, then this
  piece and square. Often worth the most.
- **Capture history**: the same idea for captures, to refine "biggest victim
  first".
- **Threats**: moving a piece that is attacked is a different thing from moving
  one that is not. Add that bit to the index.
- **Pawn structure**: plans follow pawns, so index by a small pawn hash.

**The question behind all of them:** which context makes past success a better
prediction? You can invent your own here. It is one of the best places in an
engine for original ideas, because the test is quick and the code is small.

**Pitfalls.** A larger table learns slower, since each entry is visited less. And
these tables can be bigger than the processor's fast memory; measure speed too.

Then use the total for more than ordering: a move with a terrible history can be
reduced more or skipped.

**In Python.** Each table is one more lookup and one more update at every position. Prefer one good history
over three fair ones.

## 7.3 Correcting the evaluation from search results

**Problem.** The evaluation makes *systematic* mistakes. In this kind of pawn
structure it is always half a pawn too optimistic.

**Idea.** After searching a position, compare the search's score with the static
evaluation. Store the average difference under a key that describes the *kind* of
position, for example the pawn hash. Next time, add it.

```python
errors = {}                                     # kind of position -> learnt correction

def corrected(kind, static):
    return static + errors.get(kind, 0.0)

for searched in (-40, -60, -50, -55):           # static says 0, the search disagrees
    errors["blocked centre"] = errors.get("blocked centre", 0.0) * 0.75 + searched * 0.25
    print(round(corrected("blocked centre", 0)), end=" ")            # -10 -22 -29 -36
```

It is learning during the game, it is cheap, and it helps every margin in the
search.

**Pitfalls.** Do not learn when the score is only a limit that says nothing about
the error (4.1), in check, or when the best move was a capture: that is tactics,
not a mistake of judgement.

**Decide.** Which kinds? Pawns are the obvious one. Which other description groups
positions with the same mistake?

## 7.4 Smarter reductions

Work in finer units than whole levels (say 1/1000 of one), so that several small
reasons can add up to a reduction. Then collect the reasons: history, main line or
not, improving or not, what the table said, how many replies already failed.

This is a formula with many terms, so it is a good customer for SPSA. But first
ask of each term: *why* should it matter? If you cannot say, leave it out. A
short formula you understand is also more original than a long one that resembles
someone else's.

After a reduced search surprises you, the *size* of the surprise is information.
Slightly better, or much better? It can decide how deep to search again.

## 7.5 Singular extensions

**Problem.** Sometimes there is exactly one good move: recapture or lose, block or
be mated. Such positions deserve more depth.

**Idea.** When the table suggests a strong move, ask: *is there any other?* Search
the position without that move, at about half depth, with a bar slightly below the
table's score. If nothing reaches it, the move is *singular*: search it deeper.

**Free side results.** If the others reach beta even without the best move, several
moves are good enough, and you can return at once (*multi-cut*). If the move is not
singular at all, you may even search it less.

**Pitfalls.** The search "without a move" must not store its result as if it were
the full position's. And extensions feed on each other: put a limit on how much one
line may grow, or the search never ends.

This one is delicate and valuable. Do it when the rest is stable.

## 7.6 ProbCut and a safer null move

- **ProbCut.** If a good capture still beats beta by a clear margin in a shallow
  search, it would very likely beat beta in a deep one too. A few cheap searches
  can end an expensive position.
- **Checking the null move.** At high depth a wrong null-move cutoff is expensive.
  Repeat the claim with a normal reduced search in which passing is not allowed;
  this catches zugzwang.
- **When to try it at all.** Only when the evaluation is already near or above
  beta; otherwise it mostly wastes time.

## 7.7 A sharper quiescence search

Try, one at a time: store and use the table here as well; skip captures that lose
material (4.2); skip captures that cannot reach alpha even if they succeed; include
quiet checks on the first level; stop looking at more evasions once one good one is
found.

Most of the engine's time goes here, so a 3% slower quiescence needs a real
improvement to pay for itself.

## 7.8 Several lines at once

`MultiPV` shows the best three or five moves, which people like for analysis;
`searchmoves` limits the search to some moves. Both need the root of the search to
keep a proper list of moves with scores. That list is also useful for 8.1: how much
of the work went into the best move?

**Pitfalls.** With `MultiPV 1` the engine must search *exactly* as before. Bench
proves it.

## 7.9 The big tune; release

By now there are dozens of numbers, chosen at different times against different
versions of the engine. Tune them in groups that belong together (reductions with
their histories, margins together), then SPRT the result.

Before that, clean up. Try removing each feature once. Something that was worth 10
Elo in Phase 4 may be worth nothing now, because something better does its job.

Then the ladder of 3.6, the ledger, a release.

**In Python.** The numbers are tuned for the speed of the engine. If you later compile it, or it gets
twice as fast, tune the margins and the clock again.

[Next: clock, threads, tablebases](08-clock-threads-tablebases.md)
