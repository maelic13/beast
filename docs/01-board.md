# Phase 1: The board

The board is everything the engine knows about the *rules*. It is asked millions
of questions a second: which moves exist, is the king attacked, have we been
here before. It must be exactly right, and then it must be fast, in that order.

The good news: this is the one part of an engine where correctness can be fully
proven (step 1.8). Take advantage of it. When the board is proven, every later
strange result is a search or evaluation problem, and you never have to doubt
the ground again.

[Back to the plan](../PLAN.md)

## 1.1 Colours, pieces and squares

**Problem.** A square, a file, a piece type and a move count are all small
integers. Mixing them up compiles fine and fails strangely.

**Idea.** Give each its own type, so the type checker refuses the mix-up before the
program runs.

**Options.**
- *`Enum`* is readable and safe, and slow: each use is a lookup on an object.
- *`IntEnum`* can be computed with, and gives back ordinary numbers. Still slower than a
  number.
- *Plain integer constants with `NewType`*: the type checker keeps squares and pieces
  apart, and at run time nothing is left but a number. Any number fits inside, valid or
  not.

**Pitfalls.** Decide the square order once and write it down. Most engines count
a1 = 0, b1 = 1, ... h8 = 63. With that order, `square ^ 56` flips the board top to
bottom, which you will use everywhere.

**Decide.**
- How do you say "no square" (no en passant possible)? `None` is clear, but then the type
  is no longer a plain number; a special value such as 64 is faster and easier to misuse.
- Is a coloured piece its own type, or a pair of colour and type?

**Done when** small tests cover parsing `e4`, printing it, and flipping it.

## 1.2 How to store a position

**Problem.** Two kinds of question compete. "What stands on e4?" and "where are
all the white knights?" No single layout answers both well.

**Options.**
- **An array of 64 squares (mailbox).** The first question is one lookup, the
  second a loop. Simple, and fine for a first engine. A 10x12 board with a border
  makes "did I leave the board?" easy.
- **Bitboards.** One 64-bit number per kind of piece, one bit per square. "All
  white knights" is a number, and set logic becomes processor instructions:
  *rook attacks AND enemy pieces* gives all captures at once.
- **Both.** Bitboards for sets, plus an array for "what is on this square?". Two
  copies of the truth to keep in step, but each question gets its fast answer.
  Nearly every strong engine does this.

Bitboards look strange at first. The one trick to learn is walking through the
set bits, from the lowest:

```python
squares = 0b10010010          # three "pieces", on squares 1, 4 and 7
while squares:
    lowest = squares & -squares        # keeps only the lowest set bit
    print(lowest.bit_length() - 1)     # its index: 1, then 4, then 7
    squares ^= lowest                  # remove it and go on
```

**Pitfalls.** Shifting a bitboard one file sideways wraps around the edge: a
pawn on h4 "captures" on a5 or a6. You need a mask for the edge files. Write the
test before the code; everyone makes this mistake once.

**Decide.**
- Twelve bitboards (one per coloured piece), or six by type and two by colour?
  Eight is smaller, and a white knight is then *knights AND white*.
- If you keep an array too, who is allowed to change it? One pair of functions,
  "put a piece" and "take a piece", should be the only ones that touch either.

**In Python.** Bitboards suit Python well: one operation handles many squares, and Python is slow per
operation, not per bit. `int.bit_count()` counts pieces. But Python's numbers have no 64-bit
limit: `~x` is negative and a left shift keeps growing, so mask with a full board. In compiled code with
`u64` the same masks cost nothing, and keep both forms equal.

The kind of array was decided in 0.3. If it is `vec`, use it for the 64 squares and the bitboards from
the first line: one flat array with a computed index, not lists inside lists.

**Done when** you can print a board from your structure, and a debug check
confirms that the two copies agree.

## 1.3 How to store a move

**Problem.** Moves are created, sorted, stored and compared more than anything
else. They will also sit in the big table of step 4.1, where every byte counts.

**Idea.** From-square (6 bits), to-square (6 bits), and 4 bits for what is
special: that is 16 bits.

**Options for those 4 bits.**
- *Only what the move needs to be played*: promotion piece, castling, en passant.
  Everything else (is it a capture?) is asked of the board.
- *Everything you often ask*: capture, double pawn step, castling side. Faster
  to ask, but a move is then only meaningful for the position it was made for.

**Pitfalls.** Castling can be written as "king moves two squares" or "king takes
own rook". UCI wants the first for normal chess. Pick one inside, convert at the
edge. Also keep an impossible move (a1 to a1) as "no move".

**In Python.** A move as a plain number is much cheaper than a move as an object with fields.

**Done when** every kind of move survives being packed and unpacked.

## 1.4 Attacks

**Problem.** "Which squares does this piece attack?" is the most frequent
question of all.

**Knights, kings, pawns** attack the same squares whatever stands around them.
Compute the 64 answers once when the program starts, and look them up.

**Bishops, rooks, queens** depend on what blocks them. This is the famous part.

**Options.**
- **Walk the rays.** From the square, step until something is hit. Slow and
  obviously right. Write this one *first*, whatever you choose later: it is the
  judge that tests the fast version.
- **Classical rays.** Precomputed rays plus "find the first blocker" with a bit
  trick. No large tables, moderately fast.
- **Magic bitboards.** Only the blockers on the piece's own lines matter: at most
  12 squares for a rook, so at most 4,096 patterns per square. Multiply the
  pattern by a carefully chosen "magic" number, keep the top bits, and use them
  as an index into a table of ready answers.
- **PEXT.** A processor instruction that collects exactly those blocker bits
  into a compact index. No magic number needed, but only on some processors
  (step 9.3).

What a magic number is, in small: a multiplier that sends every pattern to a slot
without two *different* answers landing in the same one.

```python
patterns = [0b0000, 0b0010, 0b1000, 0b1010]    # possible blocker patterns
answers  = ["far", "near", "far", "near"]      # what each one means

def works(magic):
    slots = {}
    for pattern, answer in zip(patterns, answers):
        slot = (pattern * magic >> 3) & 0b11   # a small index made from the pattern
        if slots.setdefault(slot, answer) != answer:
            return False                       # two different answers collide
    return True

print([m for m in range(16) if works(m)])      # the multipliers that work
```

You find magics by trying random numbers until one works. Yours will differ from
everyone else's, which is a pleasant small piece of originality.

**Two more tables worth having**: the squares *between* two squares on a line,
and the whole *line* through them. Pins and checks become one lookup each.

**Decide.**
- Find the magics at every start, or once and store them in the source? Starting
  time against a list of numbers.
- One table for all squares, or one per piece?

**In Python.** *Plain Python only:* there is an elegant answer of its own here, a `dict` per square, from
"blockers on my lines" to "attacked squares". No magic number needed. *Compiled:* a `dict` packs every
number into an object again, so one flat fixed-size array and a computed index win clearly. Try to guess
by how much before you measure.

**Done when** the fast version equals the ray walk for every square and many
thousands of random blocker sets.

## 1.5 Position state and FEN

**Problem.** The pieces are not the whole position. Two boards that look equal
can differ in castling rights, en passant or whose turn it is.

**Idea.** Collect the full state: side to move, castling rights, en passant
square, the halfmove clock (for the fifty-move rule), and a hash (1.9). FEN is
the text form of exactly this.

Separate two groups early: what a move can *recompute backwards* (the pieces) and
what it *cannot* (castling rights, en passant, halfmove clock, the captured
piece). The second group is what you must remember to take a move back (1.7).

**Pitfalls.**
- FEN comes from outside, so it can be wrong: two white kings, a pawn on the
  first rank, nine pawns, a side that could capture the king. Refuse politely.
- The en passant square is written after *every* double step in some programs,
  and only when a capture is possible in others. If you keep it when no capture
  exists, two equal positions get different hashes and a repetition is missed.

**Decide.** When exactly do you store the en passant square?

**Done when** reading and writing FEN gives back the same text for a varied list,
and a list of bad FENs is rejected without a crash.

## 1.6 Generating moves

**Problem.** List all moves of the side to move.

**Options.**
- **Pseudo-legal, then filter.** Generate moves by how pieces walk, ignoring
  whether the king ends up attacked; check that later. In a search most
  generated moves are never played, so checking late saves work.
- **Fully legal.** Work out checks and pins first, and generate only legal moves.
  Cleaner to use, more thinking to write. If in check, moves must take the
  checker, block it, or move the king; a pinned piece may move only along the pin.

**Generate in groups.** Later, the search wants captures first and often never
asks for the quiet moves (step 4.3). Make "captures and promotions" and "the
rest" separate calls from the start.

**Pitfalls.**
- En passant removes *two* pawns from one rank. A king and an enemy rook on that
  rank can suddenly see each other. No ordinary pin test finds this.
- When the king steps away from a sliding attacker, the square behind it is still
  attacked. Remove the king from the board before asking.
- Castling: the king may not start in, pass through or end in check. The rook may
  be attacked, and in queenside castling so may b1.

**Decide.** Legal or pseudo-legal? Think ahead to step 4.1: the search will also
want to know whether *one given move* (from the table) is possible here, without
generating all of them.

**In Python.** Appending to a list is fast. A generator (`yield`) is a natural way to hand out moves one
at a time, but every step has a price, and compilers handle generators less well than loops.

**Done when** perft (1.8) says so.

## 1.7 Making and unmaking moves

**Problem.** The search plays a move, looks, and takes it back, millions of times.

**Options.**
- **Copy-make.** Copy the whole board, change the copy, throw it away. Impossible
  to get "undo" wrong. Costs a copy each time, which is cheap if the board is
  small (around 100 to 200 bytes) and bad if it is not.
- **Make and unmake.** Change the one board, keep a small record of what cannot
  be recomputed, and reverse it. Less memory moved, more code to get right.

Both are used by strong engines.

**The null move.** Later (step 4.7) you want to "pass". It changes the side to
move and the en passant square, and nothing else. Write it here, with its undo.

**Pitfalls.** Castling rights change when a king or rook *moves* and also when a
rook is *captured* on its corner. A table indexed by square handles both.

**Decide.** Copy or unmake? You can measure it: perft is the perfect benchmark.

**In Python.** Unmake is probably the better choice. Copying a Python board means copying lists, which is
slow.

**Done when** making and unmaking every move in many positions gives back the
identical state, compared field by field.

## 1.8 Perft: proving the rules

**Problem.** Move generation has dozens of rare cases. You cannot think of all of
them, but you can count.

**Idea.** *Perft* counts all move sequences of a given length. The counts for
known positions are published and agreed by many programs. If yours match, your
rules are right, to a degree that is nearly proof.

| Position | FEN | 1 | 2 | 3 | 4 |
|---|---|---:|---:|---:|---:|
| Start | `rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1` | 20 | 400 | 8,902 | 197,281 |
| "Kiwipete": castling, pins | `r3k2r/p1ppqpb1/bn2pnp1/3PN3/1p2P3/2N2Q1p/PPPBBPPP/R3K2R w KQkq - 0 1` | 48 | 2,039 | 97,862 | |
| En passant traps | `8/2p5/3p4/KP5r/1R3p1k/8/4P1P1/8 w - - 0 1` | 14 | 191 | 2,812 | 43,238 |
| Promotions | `r3k2r/Pppp1ppp/1b3nbN/nP6/BBP1P3/q4N2/Pp1P2PP/R2Q1RK1 w kq - 0 1` | 6 | 264 | 9,467 | 422,333 |
| Mixed | `rnbq1k1r/pp1Pbppp/2p5/8/2B5/8/PPP1NnPP/RNBQK2R w KQ - 1 8` | 44 | 1,486 | 62,379 | |
| Quiet middlegame | `r4rk1/1pp1qppp/p1np1n2/2b1p1B1/2B1P1b1/P1NP1N2/1PP1QPPP/R4RK1 w - - 0 10` | 46 | 2,079 | 89,890 | |

(Counted for this guide with the python-chess library.)

**When a number is wrong**, use *divide*: print the count under each first move,
do the same with a program you trust, and find the move that differs. Play it,
and repeat one level deeper. You reach the exact broken position in a few steps.

**A second opinion.** Keep `python-chess` as a *test-only* dependency. Play thousands of random games and compare the legal moves at every
position. It finds cases that the six positions miss.

**Pitfalls.** Matching at depth 3 is not enough: some bugs first show at depth 5
or 6. Run the deep counts as a slow test that you start by hand.

**In Python.** Depth 4 or 5 is as far as patience goes. That is fine; the random comparison covers the
rest.

**Done when** all positions match as deep as you have patience for, and the
random comparison runs clean. Write down the perft speed too, as a first
benchmark.

## 1.9 Hashing a position

**Problem.** The search needs to recognise a position it has seen before,
instantly.

**Idea (Zobrist hashing).** Give every "piece on square" fact a random 64-bit
number. A position's hash is all its facts combined with XOR. The beauty: XOR is
its own undo, so a move updates the hash with a few operations instead of
recomputing it.

```python
import random
random.seed(1)
fact = {name: random.getrandbits(16) for name in ("Ng1", "Nf3", "Ke1", "black to move")}

before = fact["Ng1"] ^ fact["Ke1"]
after  = before ^ fact["Ng1"] ^ fact["Nf3"] ^ fact["black to move"]     # the knight moved
direct = fact["Nf3"] ^ fact["Ke1"] ^ fact["black to move"]              # from nothing
print(after == direct)      # True
```

Include the side to move, castling rights and the en passant file.

**More hashes later.** Some ideas in phases 6 and 7 want a hash of only the pawns,
or only the pieces of one colour. Put the update in one place, so another hash is
one more line.

**Decide.** Random numbers from where? A fixed seed gives the same hash on every
run, which makes bugs repeatable. You want that.

**Done when** a debug check recomputes the hash from nothing after every move in
the perft tests and always agrees.

## 1.10 Draws by rule

**Problem.** Repetition, the fifty-move rule and "nobody can win" all end a game.
The search must see them coming, or it will happily repeat a won position.

**Idea.** Keep the hashes of all positions since the start of the game. A
repetition can only reach back to the last capture or pawn move, because those
can never be undone; the halfmove clock tells how far to look. Only positions
with the same side to move matter, so look at every second one.

**Options.**
- In the search, treat the *second* occurrence as a draw already. If a side could
  repeat once, it could repeat again. This saves a lot of searching.
- Before the root of the search, count honestly: two earlier occurrences.

**Pitfalls.**
- Checkmate on the move that completes fifty wins; mate comes first.
- "Insufficient material" is narrower than it feels. King and two knights against
  a king is not a draw *by rule*.
- The board must know the game's history, not only the current position. UCI sends
  the whole move list for exactly this reason.

**In Python.** A plain list of hashes is enough.

**Done when** tests cover a threefold in the game, a twofold in the search, a
capture that breaks the chain, and mate at move fifty.

[Next: the first engine](02-first-engine.md)
