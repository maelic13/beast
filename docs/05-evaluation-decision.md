# Phase 5: Hand-written evaluation or a network?

The search now asks a very good question billions of times: "how good is this
position?" So far it gets a very simple answer. This phase does not build the
real evaluation. It gives you enough first-hand experience to *choose* one, and
then to write the plan for it.

[Back to the plan](../PLAN.md)

## 5.1 What an evaluation has to do

It gets a position and returns a number, without searching. Three demands pull
against each other:

- **Accurate**: the number should say who will win.
- **Fast**: it is called at a large share of all positions. An evaluation that is
  twice as slow must be clearly smarter to pay for itself.
- **Steady**: small changes on the board should mean small changes in the number.
  The search's margins (4.8) rely on that.

It does not need to see tactics. The search does that.

## 5.2 The two families

**A hand-written evaluation** adds up ideas a chess player would recognise: this
pawn is passed, that king is exposed, the bishop pair is worth half a pawn. You
write the ideas; a tuner sets the numbers.

**A network** (NNUE) learns the ideas itself from millions of positions. You
design the shape, produce the data and train it. Its trick is in the name,
*efficiently updatable*: the first layer is a sum over the pieces on the board, so
when one piece moves you subtract one column and add another instead of starting
again.

```python
column = {"Ng1": [3, -1, 0], "Nf3": [5, 2, 1], "Ke1": [0, 4, -2]}   # learnt weights

def add(total, name, sign):
    return [t + sign * c for t, c in zip(total, column[name])]

total = add(add([0, 0, 0], "Ng1", 1), "Ke1", 1)      # the position, from nothing
moved = add(add(total, "Ng1", -1), "Nf3", 1)         # Nf3: only two columns touched
again = add(add([0, 0, 0], "Nf3", 1), "Ke1", 1)      # the new position from nothing
print(moved, moved == again)                         # [5, 6, -1] True
```

| | Hand-written | Network |
|---|---|---|
| What you learn | Chess knowledge, tuning, how terms interact | Machine learning, data, fast array code |
| Engine code | A lot: many small steps, which Python is worst at | Little: a few large steps on arrays, which `numpy` is best at |
| Work outside the engine | A tuner, some hundred thousand games' positions | Training on a graphics card, tens of millions of positions or more |
| You can explain a score | Yes, term by term | Hardly |
| Ceiling | High, and then a wall | Clearly higher; every top engine uses one |
| Speed of progress | Steady, small steps | Little for a long time, then a jump |
| Originality | Hard: good classical terms are well known, and it is easy to end up near a famous engine | Easier: your data and your shape make your network |
| What can go wrong | Endless polishing | Weeks lost to a data or training mistake you cannot see |

They are not enemies. A hand-written evaluation can produce the first training
data for a network, and can be replaced later. A *small* hand-written evaluation
followed by a network is a respectable third road.

**In Python.** The balance is different here than in a fast language. Every hand-written term makes the
engine clearly slower. A small network, whose first layer is updated move by move with plain
`numpy`, may fit surprisingly well. This is a guess and worth an experiment. The network of
3.3.3 is something else: a general library evaluates the whole position from nothing each
time, which costs a lot per call. Training stays in its own project, `net_trainer`.

## 5.3 Positions with results

Both roads need the same thing first: positions, each with the result of the game
it came from.

**Idea.** Let the engine play itself at a very fast setting, many thousands of
games from varied openings, and save positions.

**Which positions?** Quiet ones: not in check, best move not a capture. In the
others the evaluation is not supposed to know the answer. Skip the first moves,
which come from the book. Not too many from one game, since they are nearly the
same position with the same result.

**Split by game**, not by position: some games to learn from, others only for
checking. If positions of one game land in both groups, the check is worthless.

**Whose games?** Your own engine's. Data labelled by a stronger engine teaches you
to imitate that engine, and makes yours less your own.

**Pitfalls.** All games from one engine contain only positions that engine likes.
Random first moves help variety.

**In Python.** Self-play is slow at this speed. Start it in the evening on several cores, one process each,
and save as you go.

**Done when** there is a file with some hundred thousand positions, a written
recipe that could produce it again, and a check that wins, draws and losses look
sensible.

## 5.4 The bridge experiment: fitted piece-square tables

This one experiment touches both roads, and it takes days instead of months.

**Problem.** Your tables from 2.3 are guesses.

**Idea.** Turn the evaluation into a predicted result between 0 (loss) and 1 (win)
with an S-shaped curve. Compare with what really happened. Nudge every number in
the direction that makes the predictions better, and repeat. This is called
*Texel tuning* in computer chess, and *logistic regression* everywhere else.

```python
from math import exp

games = [({"pawn": 1}, 1), ({"pawn": 1}, 1), ({"pawn": 1}, 0),       # features, result
         ({"rook": 1}, 1), ({"rook": 1}, 1), ({"rook": 1}, 1), ({"rook": 1}, 1), ({"rook": 1}, 0),
         ({"rook": 1, "pawn": -1}, 1), ({"rook": 1, "pawn": -1}, 0)]
worth = {"pawn": 0.0, "rook": 0.0}

for _ in range(5000):
    for position, result in games:
        score = sum(worth[name] * count for name, count in position.items())
        expected = 1 / (1 + exp(-score))
        for name, count in position.items():
            worth[name] += 0.01 * (result - expected) * count
print({name: round(value, 2) for name, value in worth.items()})      # the rook is worth more
```

**Why it is a bridge.** Fitted piece-square tables *are* the smallest possible
network: one layer, one column of one number per piece and square. Give each
column 256 numbers instead of one, add a second layer, and it is an NNUE. Give the
sum more hand-made features instead, and it is a classical evaluation. You will
have done the common part of both.

**The tool.** A small tuner is enough: Python with numpy, fed by a file in which the engine
has written the features of each position. It is a tool, so an agent may help; writing it
yourself is a good weekend.

**Pitfalls.**
- Keep an eye on the error on the *checking* games. When it stops falling, stop.
- A smaller error is not a stronger engine. The SPRT decides, as always.
- Look at the result. Does the knight still like the centre? A strange number on a
  square that rarely occurs is normal; a strange pattern is a bug.

**Done when** the fitted tables beat the hand-made ones in an SPRT, or you
understand why not.

## 5.5 Decide

You now have a strong search, a data pipeline and one fitted evaluation. Answer in
writing, then put the result in the decision log.

1. What did I enjoy more in 5.4: thinking about chess features, or making data and
   training work?
2. What do I want from Beast next year: to understand positional chess in
   code, or to be as strong as possible?
3. How many hours a week do I have, and is there a graphics card for training?
4. How much does "original" weigh? Which road makes that easier for me?
5. If I choose hand-written: at what point would I stop polishing? If I choose a
   network: what do I do if the first one loses to the tables?

There is no wrong answer. If strength per hour is all that counts, the network wins. If the goal is to *understand* an evaluation,
the hand-written road teaches more chess.

A decision made here can be revised. The search, the tests and the data serve
either.

## 5.6 Write Phase 6

Together with an agent, turn the chosen road into a chapter like the others: small
steps, options, pitfalls, a test for each. Raw material for that conversation:

**If hand-written**, roughly in this order:
pawn structure (isolated, doubled, passed; computed rarely, so remember it by a
pawn hash) · how many squares each piece can go to · king safety (the one part
where the whole is more than the sum) · threats · piece details such as open files
and outposts · passed pawns in endgames · knowing that some won-looking endings
are draws · a tool that shows each term's share of a score · fitting everything
together, repeatedly.
For each term, start from the chess idea and write your own definition of it. That
is where originality is won or lost.

**If a network:**
a written contract of the exact arithmetic (the trainer and the engine must agree
to the last digit) · the smallest network that could work, one hidden layer ·
loading it and computing from nothing, slowly and correctly · the incremental
update, tested against that · a faster form of it, tested against that · a first
training run whose only goal is to beat the tables · then more data, then a larger
or cleverer shape, one change at a time.

**Either way**, the search margins are measured in the old evaluation's units and
must be tuned again.

**Done when** `PLAN.md` has a Phase 6 with steps, and a chapter `06-...md` explains
them.

[Next: advanced search](07-advanced-search.md)
