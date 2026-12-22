# Phase 2: The first engine of my own

At the end of this phase the engine plays complete games on your own code. It
will be simple, and it should already beat 3.3.3, mostly because its own board is
faster than a general library.

Resist adding clever things here. The phase after next adds them one at a time,
each with a test that shows what it is worth. That only works from a plain start.

[Back to the plan](../PLAN.md)

## 2.1 Speaking UCI

**Problem.** Chess programs talk to engines through text lines: `position`, `go`,
`stop`. The full text is in `uci_specification.txt`.

**Idea.** Keep two jobs apart: turning a line of text into a *command*, and
*doing* the command. The first is then easy to test without an engine.

**Know these from the start.**
- `isready` must be answered even during a search.
- `go` has many forms: a clock (`wtime`, `winc`, `movestogo`), a fixed time, a
  depth, a number of nodes, or `infinite`. Read them all now, even those you will
  only use later. `nodes` is worth the most to you: it makes tests repeatable.
- Unknown words are ignored, not an error.

**Pitfalls.** Output is buffered when it goes to another program. If you forget
to flush, everything works in your terminal and hangs in the chess program.
3.3.3 also prints a banner before anyone asked; stay silent until `uci`. And it stops with
an error message when a `position` command contains an illegal move, which loses the game.

**Decide.** What happens to the current position when a `position` command
contains an illegal move? Any consistent answer is fine.

**Done when** `colosseum-cli engine check <exe>` is satisfied.

## 2.2 Searching while listening

**Problem.** The engine must think and hear `stop` at the same time.

**Options.**
- **Two threads**: one reads commands, one searches. They share a single "please
  stop" flag. This is the usual solution, and it is the first step to many
  threads later.
- **One thread that peeks at the input** now and then. No sharing, but awkward to
  do on every operating system.

**Idea.** The search looks at the flag and at the clock every few hundred positions. Asking
at every position, as 3.3.3 does with its timer and its queue, is measurable waste.

**Pitfalls.**
- A `stop` that arrives just *before* the search starts must not be lost, and an
  old one must not kill the next search. Think through who resets the flag, and
  when.
- `quit` during a search must end the program quickly.
- 3.3.3 throws away any command except `stop` and `quit` that arrives during a
  search. Queue them or answer them, but do not lose them.

**In Python.** Threads take turns: in the usual Python only one runs at a time. That is fine here, because
the listening thread mostly waits. At 30,000 positions a second, 2,000 positions are 70
milliseconds, so check more often than faster engines do.

**Done when** a script that sends `go infinite`, `isready`, `stop`, and fast
start-stop pairs a thousand times always gets exactly one `bestmove` per `go`.

## 2.3 A small evaluation to start with

**Problem.** The search needs *some* opinion about positions. The real evaluation
waits until Phase 5.

**Idea.** Two ingredients take you a long way:
- **Material**: what the pieces are worth.
- **Placement**: a small table per piece saying where it likes to stand. Knights
  like the centre, kings like a corner.

Kings show why one table is not enough: in the endgame the king belongs in the
centre. So keep two values for everything, one for the middlegame and one for the
endgame, and mix them by how many pieces are left. This is called a *tapered*
evaluation.

```python
def tapered(middlegame, endgame, phase):      # phase: 1.0 all pieces, 0.0 none
    return middlegame * phase + endgame * (1 - phase)

print(tapered(-40, 30, 1.0), tapered(-40, 30, 0.5), tapered(-40, 30, 0.0))
# a king in the centre: -40.0 at first, -5.0 halfway, 30.0 in the endgame
```

**Write your own tables.** Many are published, and it is tempting to paste one.
Do not: these are the numbers everyone recognises. Describe each piece by a simple
rule instead (distance from the centre, rank advanced) and let the rule fill the
table. Step 5.4 will replace them with values learnt from your own games.

**Pitfalls.** The search expects the score from the side to move's point of view.
Getting the sign wrong produces an engine that plays beautifully for the
opponent. Test: a position and its colour-swapped mirror must score the same.

**Decide.** Whole numbers, and what is one unit? A hundredth of a pawn is the
custom. Finer units lose less to rounding when many small terms are added.

**In Python.** The network and the random evaluation of 3.3.3 can wait. Keep the idea of exchangeable
evaluations, but make sure that choosing one costs nothing at each position.

**Done when** the mirror test passes on a few hundred positions.

## 2.4 From minimax to alpha-beta

**The idea of minimax.** I choose my best move, assuming you answer with your
best. The value of a position is the best of the values after my moves, each seen
from your side with the sign flipped.

**The idea of alpha-beta.** Suppose my first move guarantees me +1. I look at a
second move and find *one* reply that leaves me at 0. I can stop looking at that
move: how bad it is exactly does not matter. The search carries two bounds: what I
already have (alpha), and what the opponent already has elsewhere (beta). When a
score reaches beta, the opponent would never allow this position, so stop.

It gives **exactly the same answer** as minimax with far less work, and how much
less depends on looking at good moves first. With perfect order the depth
roughly doubles for the same effort. Most of Phase 4 is about that sentence.

```python
def search(tree, alpha, beta, seen):
    if isinstance(tree, int):              # a leaf: its score for the side to move
        seen.append(tree)
        return tree
    best = -99
    for child in tree:
        best = max(best, -search(child, -beta, -alpha, seen))
        alpha = max(alpha, best)
        if alpha >= beta:
            break                          # the opponent will avoid this position
    return best

good_first = [[3, 5, 6], [1, 9, 9], [2, 9, 9]]
bad_first  = [[1, 9, 9], [2, 9, 9], [3, 5, 6]]
for tree in (good_first, bad_first):
    seen = []
    print(search(tree, -99, 99, seen), "leaves visited:", len(seen))
# 3 leaves visited: 5
# 3 leaves visited: 9
```

Same answer, half the work, only because the best branch came first.

**Options.** *Fail-hard* returns only values between the bounds. *Fail-soft*
returns the best value really seen, even outside them. Fail-soft gives the table
in 4.1 better information. 3.3.3 is fail-hard.

**A good test.** Write plain minimax too, just for testing. At small depths both
must give the same score on every position. This one test will catch bugs for
years, as long as no pruning that changes results is switched on.

**Decide.** One function for both sides ("negamax", as above) is the custom. How
will the search signal "stopped, ignore this result" up the tree?

**In Python.** Raising an exception to leave a deep search is natural and cheap when it happens once. Make
sure the board is restored afterwards.

**Done when** the minimax comparison passes at depths 1 to 4.

## 2.5 Scores: mate, draw and infinity

**Problem.** Mate is not "a lot of points". Mate in two must beat mate in five, or
the engine will shuffle around in a won position forever.

**Idea.** Use whole numbers with a few reserved zones: a huge number for "mate
now", minus one for every move it is away *from the root*. Everything near that
number is a mate score, and everything below is a normal evaluation. Counting from
the root (not by remaining depth, as 3.3.3 does) keeps the value of the same mate
stable.

UCI wants `score mate 3` in *moves*, not half-moves. No legal moves and not in
check is stalemate: zero.

**Pitfalls.**
- Leave room between the largest evaluation and the smallest mate score, and
  check it with an assertion.
- Negating the smallest integer overflows. Choose an "infinity" that is safe to
  negate.
- If a draw can be claimed at the root, still return a legal move. 3.3.3 answers
  `0000`.

**Decide.** Is a draw exactly zero? Some engines add a tiny bit of noise so the
search does not get stuck between equal draws.

**In Python.** `float("inf")` works, but it mixes two kinds of numbers, and compilers dislike that. Python's
whole numbers cannot overflow; compiled fixed-size ones can.

**Done when** the engine announces known mates in 1, 2 and 3 correctly from both
sides, and the number falls by one with each move played.

## 2.6 Iterative deepening and the main line

**Problem.** You never know how deep the time will allow.

**Idea.** Search depth 1, then 2, then 3, and stop when time is up. It sounds
wasteful, but each depth costs several times the last, so all the earlier ones
together are cheap. And they pay for themselves: the best move of depth 6 is an
excellent first guess at depth 7.

The *principal variation* is the line the engine expects. You need it for output
and for that first guess.

**Options for storing it.** A triangular table (each depth keeps its line and
copies the child's), or a small list per level, or reading it from the hash table
later (simple, sometimes cut short).

**Pitfalls.** When time runs out in the middle of depth 9, its half-finished
result is only trustworthy if the first move was completed. The safe version:
always play the move of the last completed depth. The better version is worth a
test later.

**In Python.** Python limits recursion to about 1,000 levels. A search never goes that deep, but an endless
quiescence bug will, and then the error message is helpful.

**Done when** the engine prints an `info` line per depth, the line it prints is
legal, and it always has a move even if stopped at once.

## 2.7 Quiescence search

**Problem.** Stop counting in the middle of an exchange and you think you won a
queen, one move before it is taken back. This is the *horizon effect*.

**Idea.** At the end of the normal search, keep going with captures only, until
the position is quiet. Nobody is forced to capture, so the side to move may also
stop and accept the evaluation as it is. This is called *standing pat*.

**Options.** Which moves belong here? Captures, surely. Promotions, almost
certainly. Checks are debatable: they find tactics and can explode. Start without
them and test later (7.7).

**Pitfalls.**
- In check you may *not* stand pat: you must move. Search all evasions, and if
  there are none it is mate. 3.3.3 gets this wrong.
- This part is where most positions of the whole search are. Its speed matters
  most.

**Done when** the engine no longer grabs a protected pawn with its queen at depth
1, and you have seen what share of all positions are quiescence positions.

## 2.8 A first move order

**Problem.** 2.4 showed that order is everything.

**Idea.** Take the most valuable victim with the least valuable attacker first
(MVV-LVA). Before that, the best move from the previous depth. Quiet moves come
last, in any order for now.

**Tip.** You do not need to sort the whole list. Pick the best remaining move each
time; most of the time you never get to the third.

**Done when** you have measured how many positions a fixed depth needs before and
after. Write the numbers down. It is the most impressive table you will make in
this phase.

## 2.9 A first time manager

**Problem.** Losing on time is a lost game, whatever the board says.

**Idea.** Two limits. The *soft* one says "do not start another depth", since it
would not finish. The *hard* one says "stop now". Base the soft limit on the time
left divided by a guess of the moves left, plus most of the increment. The hard
limit is some multiple, but never close to all the time left.

Subtract a safety margin for the delay between you and the chess program (the
`Move Overhead` option).

**Pitfalls.** Work the numbers for ugly cases: 5 milliseconds left with a 10
millisecond margin; `movestogo 1`; an increment larger than the clock. 3.3.3
computes a negative time here and then plays a random move.

**Decide.** How many moves do you expect a game to last? Look at the test games
rather than guessing.

**In Python.** The garbage collector can take time at a bad moment. Leave a somewhat larger margin, and try
`gc.disable()` during a search while watching the memory.

**Done when** a few hundred very fast games end without one loss on time.

## 2.10 Bench: the engine's fingerprint

**Problem.** You tidied up the code. Did you change how it plays?

**Idea.** A `bench` command searches a fixed list of positions to a fixed depth
and prints the total number of positions visited. The number is a fingerprint. If
you only made the code cleaner or faster, it must stay **exactly** the same. If it
changed, you changed the chess.

This small thing is one of the best tools in engine work. Write the number into
the commit message of every engine change.

**Requirements.** Deterministic: no clock, no randomness, cleared tables, one
thread. The same on Windows and Linux, and the same in plain and compiled form. 30 to 50 positions of all kinds, taken from
your own games, checked to be legal.

**Tip.** The match wrapper of step 0.8 reads a line of the form `Nodes searched : 1234`. If
yours prints the same, the tool works without changes.

**In Python.** String hashes change from run to run, so never let the order of a `set` of strings decide
anything.

**Done when** two runs, two machines, and plain and compiled all agree.

## 2.11 `python-chess` leaves the engine; release 4.0.0

Delete the old modules and move the dependency to the tests. Play the
new engine against 3.3.3 with the method of [Phase 3](03-measuring.md): 3.2
to 3.4 are short, and you need them here. The result should be crushing. If it is
not, something is broken, and now is the time to find it.

**Done when** the match is in the ledger, the README describes the new engine, and
4.0.0 has been released with a tag ([0.7](00-repository.md#07-releases-from-a-tag)).

[Next: measuring strength](03-measuring.md)
