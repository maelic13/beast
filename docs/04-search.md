# Phase 4: The search

A chess position has about 35 moves. Looking five moves ahead for both sides means
more positions than any computer can visit. Strong engines reach depth 25 in
seconds. They do it with two ideas, and everything in this chapter is one or the
other:

- **Look at the best move first**, so alpha-beta can cut the rest.
- **Spend less on moves that probably do not matter**, and more on those that do.

The second idea is a gamble every time: you skip something without proof. A good
search makes many small gambles that are nearly always right, and checks the ones
that turn out surprising.

**How to work through this chapter.** One step, one commit, one SPRT. Expect some
to be worth 100 Elo and some nothing. The order matters: the table and good
ordering come first because everything after them relies on trying the best move
early. If a step fails its test, first suspect a bug, then the starting number,
then the idea.

[Back to the plan](../PLAN.md)

## 4.1 The transposition table

**Problem.** Different move orders reach the same position. And each new depth of
iterative deepening visits everything again.

**Idea.** A big fixed-size table indexed by the position hash. After searching a
position, store what you learnt. When you meet it again, look it up.

**What to store.** Part of the hash (to recognise the position), the best move,
the score, the depth, and what *kind* of score it is. The last one is the subtle
part. Alpha-beta often stops early, and then the score is only a limit:

- *exact*: all moves searched, a real value;
- *at least*: we stopped because it was already too good;
- *at most*: no move was good enough.

An "at least 50" can end the search if you needed 40. It says nothing if you
needed 60.

**The two uses.** If the stored depth is enough and the kind fits, take the score
and return. If not, still take the *move* and try it first. The second use is the
more valuable one.

**Options.**
- *Which slot?* Hash modulo size is a slow division; a power-of-two size allows a
  mask; a multiplication trick allows any size.
- *What to overwrite?* Always replace is simple. Keeping the deeper one fills the
  table with old deep results. Real tables look at depth and age together; start
  simple, improve in 7.1.

**Pitfalls.**
- **Mate scores.** "Mate in 5 from the root" is a different number seen from a
  position three moves in. Store the distance from the *position*, and convert
  when reading and writing. Almost everyone gets this wrong once.
- **Two positions, one slot, matching key bits.** Rare, but it happens in long
  runs. The stored move may be illegal here: check it before playing (1.6).
- **Repetition.** A score that was a draw because of the game's history is not
  true elsewhere. This has no clean cure; do not return early from the table at
  the root, and be careful near fifty moves.

**Decide.** How many bytes is an entry? 16 is comfortable, 10 to 12 fit more.
What happens on `ucinewgame`?

**In Python.** *Plain Python only:* a `dict` from hash to a tuple is the easy table, and a good one. It has
no size limit, so memory grows: clear it, or drop old entries, at some size. *Compiled:* use the
fixed-size array of 0.3, with an entry packed into one or two 64-bit numbers. The question of what to
overwrite is then real, and the same table can later be shared between processes (8.3).

**Done when** the same depth takes far fewer positions, the mate tests still pass,
and the SPRT ends quickly.

## 4.2 Static exchange evaluation

**Problem.** "Queen takes pawn" looks like winning a pawn. It is, unless the pawn
is protected.

**Idea.** Look at a single square and play out all captures there, always with the
cheapest piece, each side stopping when continuing would lose. No search and no
board changes, just the list of attackers.

```python
def exchange(values):
    """values: worth of the pieces captured on one square, in order."""
    gain = 0
    for value in reversed(values[1:]):     # work backwards from the last capture
        gain = max(0, value - gain)        # each side may also stop
    return values[0] - gain                # the first capture is the question itself

print(exchange([1, 9]))        # queen takes a pawn, a pawn takes the queen: -8
print(exchange([3, 1, 1, 5]))  # pawn takes knight, pawn takes pawn, rook takes pawn, pawn takes rook: 2
```

**Options.** Return the full value, or only answer "is it at least X?". The
yes-or-no form can stop early and is all the search ever asks.

**Pitfalls.** When a rook captures, another rook may stand behind it (an *X-ray*).
Pinned pieces may not really be able to capture; many engines handle this only
roughly. Decide what you do and test it.

**Done when** a hand-made list of exchanges gives the results you worked out on
paper.

## 4.3 Picking moves in stages

**Problem.** If the first move ends the search of a position, all work on the
other thirty was wasted, including generating them.

**Idea.** Produce moves lazily: first the move from the table, before generating
anything; then captures that do not lose material; then promising quiet moves;
then the other quiet moves; finally the losing captures.

**Options.** A small state machine that hands out one move at a time is common. A
simpler version generates everything and gives each move a score. Compare them:
the lazy one is faster, the simple one is easier to change.

**Pitfalls.** The table move must not come a second time later. And test that the
picker returns *every* legal move exactly once; a forgotten move is a silent,
expensive bug.

**In Python.** Generating everything and sorting is one quick built-in call. The staged version may *not*
pay here: Hydra tried delaying generation and saw no gain in speed. Measure it.

**Done when** that test passes on thousands of random positions.

## 4.4 Killers and history

**Problem.** Captures are ordered by material. How do you order quiet moves, when
nothing is captured?

**Idea.** Ask what worked recently.

- **Killers.** A quiet move that refuted one line at this depth often refutes its
  neighbours too. Remember one or two per level.
- **History.** A table with a number for each move (say by from- and to-square).
  Goes up when the move causes a cutoff, down when it was tried and did not.

**The important detail** is that old news must fade. A neat way: move the number a
*fraction* of the way towards its limit. The closer it is, the smaller the step,
so it can never overflow and it always adapts.

```python
LIMIT = 1000
value = 0
for bonus in [300, 300, 300, 300, -300, -300]:
    value += bonus - value * abs(bonus) // LIMIT
    print(value, end=" ")
# 300 510 657 760 232 -137
```

Notice that after four successes, two failures are enough to change its mind.

**Decide.** Punish the quiet moves that were tried before the one that worked? How
does the size of the bonus grow with depth? Should history survive from one move
of the game to the next?

**In Python.** One flat list with an index computed from the move is faster than lists inside lists.

**Done when** the share of cutoffs that happen on the first move goes up. Measure
it; around 90% is a healthy search.

## 4.5 Principal variation search

**Problem.** If the first move is usually best, why search the others with full
care?

**Idea.** Search the first move normally. For each other move, ask only a yes-or-no
question: "are you better than what I have?" That is a search with a window of
width one, and it is much cheaper. If the answer is a surprising yes, search it
again properly.

This divides positions into those on the main line and all the others. Nearly
every later step treats the two differently: gambles are made off the main line,
care is taken on it.

**Options.** A yes-or-no parameter, or two separate functions. The second is faster and
repeats code.

**Pitfalls.** With poor move order it is *slower*, since many moves are searched
twice. That is why it comes after 4.4.

**Done when** the score at fixed depth is the same as before, with fewer
positions.

## 4.6 Aspiration windows

**Idea.** The score of depth 11 will be close to that of depth 10. So start with a
narrow window around it. If the result falls outside, widen and repeat.

**Decide.** How wide at first, how fast to widen, and whether to widen both sides
or only the one that failed. A window that is too narrow repeats too often.

**Pitfalls.** If the search fails low, the position is worse than believed. That
is a bad moment to run out of time (see 8.1).

## 4.7 Null-move pruning

**Problem.** Many positions are so good that details do not matter.

**Idea.** *Pass.* If I do nothing at all, the opponent moves twice, and I am
*still* above beta, then a real move would certainly be enough. Test it with a
search several levels shallower, and return if it holds. It is one of the
largest single gains there is.

**When it lies.** In *zugzwang*, having to move is bad, so passing is an unfair
advantage. This is typical for pawn endings. The usual guard: do not try it when
the side to move has only pawns and a king.

**Do not use it** when in check (passing would lose the king), or twice in a row.

**Decide.** How much shallower? A fixed amount, or more when the depth is large and
the position is clearly winning? What do you do with a mate score that comes from
a null move?

**Done when** it passes its SPRT, and a few zugzwang endings are still solved.

## 4.8 Trusting the evaluation near the leaves

**Idea.** Close to the end of the search, the evaluation is a good prediction of
the result. Two gambles use it:

- *Far above beta* with little depth left: assume it stays above, and return.
  (Reverse futility pruning.)
- *Far below alpha*: assume only a capture can save it, and go straight to
  quiescence. (Razoring.)

"Far" is a margin that grows with the remaining depth.

**How to choose the margin yourself.** Instead of looking it up, measure it.
Record, for many positions, the evaluation and the score a deeper search returns.
The spread of the difference tells you how wrong the evaluation tends to be at
each depth. That *is* the margin.

**Pitfalls.** Never do this in check, on the main line, or with mate scores near.

## 4.9 Late move reductions

**Problem.** With good ordering, the twentieth move is almost never best.

**Idea.** Do not skip it; search it *less deeply*. If it surprises you by beating
alpha, search again at full depth. The gamble corrects itself, so it can be bold.
Together with 4.7 this gives the engine most of its depth.

**The shape.** Reduce more for later moves and for larger depths, both growing
slowly. A logarithm of each is the common shape; it is not the only one. Draw a
few on paper and look at what they do at depth 5 and at depth 20.

**Then adjust.** Less for moves with good history, on the main line, or giving
check. More when the position is getting worse. Each adjustment is its own small
experiment.

**Pitfalls.** Reducing the first moves hurts. Reducing captures as much as quiet
moves hurts. A second search at reduced depth, then a third at full width: write
down the ladder of re-searches on paper before coding it. This is where 4.5
and this step meet and where most bugs are.

**In Python.** Draw your reduction table with a plotting library before you play a game with it.

**Done when** it passes, and you have *looked* at a few lines to see what it
reduced.

## 4.10 Skipping moves

Reductions make a move cheaper. Near the leaves you can go further and leave it
out:

- **Late move pruning.** After enough quiet moves at low depth, drop the rest.
- **Futility pruning.** If the evaluation plus a margin cannot reach alpha, quiet
  moves will not help.
- **Exchange pruning.** Skip moves that lose too much material by 4.2.

**The safety rule for all three.** Never skip until at least one move has been
searched and it did not end in being mated. Otherwise the engine skips
everything and reports a mate that is not there.

**Decide.** These overlap: each one makes the others less useful. Add them one by
one and see which still pay.

**In Python.** From 4.7 to here, each idea is ten to thirty lines, and every position saved counts more than
in a fast engine. Give each one a switch, print what was cut, and check by hand whether it
deserved it.

## 4.11 Searching deeper where it matters

- **Check extension.** A side in check has few replies, so an extra level is cheap
  and avoids stopping in the middle of an attack. Extending everything can
  explode; perhaps only checks that do not lose material.
- **No table move?** Then this position is unknown territory with poor ordering.
  Some engines search shallower first to find a move, others simply reduce it by
  one and get it right next time. The second is simpler and usually as good.
- **Mate distance.** If you already have a mate in 3, no line longer than that is
  interesting. Exact, not a gamble.

The most powerful extension, *singular*, waits until 7.5.

## 4.12 Is the position improving?

**Idea.** Compare the evaluation with your own previous turn, two levels up. If
things are getting better, the search should be careful about cutting; if worse,
bolder. One bit of information, and it improves almost every gamble above.

**Pitfalls.** If you were in check two levels up, there is no evaluation to
compare. Decide what to do then.

## 4.13 Tuning numbers with games (SPSA)

**Problem.** You now have perhaps thirty numbers: margins, factors, limits. They
influence each other. Testing one value at a time would take years.

**Idea.** Shift *all* numbers a little, each randomly up or down. Play a few games
between "these shifts" and "the opposite shifts". Whoever wins, move everything a
tiny step that way. One result says almost nothing, but over tens of thousands of
games the luck averages out and the real direction remains.

```python
import random
random.seed(3)

def noisy_result(a, b):                       # who wins? mostly luck
    skill = lambda p: -(p[0] - 7) ** 2 - 0.2 * (p[1] - 2) ** 2       # the best is (7, 2)
    return skill(a) - skill(b) + random.gauss(0, 20)

point = [0.0, 10.0]
for step in range(4000):
    shift = [random.choice((-1, 1)) for _ in point]
    plus  = [p + s for p, s in zip(point, shift)]
    minus = [p - s for p, s in zip(point, shift)]
    result = noisy_result(plus, minus)
    point = [p + 0.004 * result * s for p, s in zip(point, shift)]
print([round(p, 1) for p in point])           # close to 7 and 2
```

**What the engine needs.** A way to change these numbers from outside: a special
build that lists each one as a UCI option. The normal build has them fixed.

**Pitfalls.**
- Each number needs a sensible step: large enough to change play, small enough not
  to break it.
- A number that has no effect wanders randomly. That is not an improvement.
- Tuning does not repair a wrong idea or a bug.
- The final values must still win an SPRT against the old ones. Sometimes they do
  not.

**In Python.** A tune needs as many games as for any other engine. Keep the group small, five to ten
numbers.

**Done when** one small tune (five numbers) has run end to end. Do not tune
everything now: a new evaluation in Phase 6 changes most of these numbers. The
big tune is 7.9.

## 4.14 Checkpoint; release 4.1.0

Play the ladder of 3.6. Expect a jump of several hundred Elo over 4.0.0, with an
evaluation that is still a toy. Write down in the ledger what each step was worth.
Then release, and take a break; you have a real chess engine.

**A look back.** Which three steps gave the most? Which surprised you? Is any
feature kept only because everyone has it? Remove it and test. Simpler is better
when nothing is lost.

[Next: hand-written evaluation or a network?](05-evaluation-decision.md)
