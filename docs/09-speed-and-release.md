# Phase 9: Speed and release

Speed is strength, and nowhere more than in Python, where every position is expensive. It is
also the one kind of improvement you can prove without many games: bench stays the same, and
the time goes down.

[Back to the plan](../PLAN.md)

## 9.1 Finding where the time goes

**Problem.** Your guess about the slow part is wrong. Everyone's is.

**Idea.** `cProfile` counts calls and time for every function. It makes small functions look
slower than they are, so use it to find candidates and a stopwatch to decide. A *sampling*
profiler looks at the program from outside now and then, and disturbs it less.

**Comparing two versions.** Runs vary by a few percent for no reason. Alternate old and new
several times, on a quiet computer, and compare the middle values.

**Rules of thumb for plain Python.**
- Fewer steps win, not cheaper steps. One built-in call that does much beats ten clever lines.
- Calls are expensive. A tidy one-line helper can cost more than its content.
- Names cost. `self.board.pieces` is two lookups after `self`; keep it in a local variable
  inside a hot loop.
- Objects cost. Numbers and tuples are cheaper than instances.
- Searching fewer positions beats all of the above.

If step 0.3 decided for compiled code, small clear functions are fine again, and the first
question becomes: which call still goes back to plain Python?

## 9.2 Memory, caches and layout

In plain Python, everything is an object somewhere in memory, and you cannot do much about it.
What still helps:

- **Compute late.** Do not calculate what an early return makes useless.
- **Compute once.** Attack sets are needed by several parts of the evaluation.
- **Remember evaluations** of positions, and of pawn structures, in small tables.
- **`__slots__`** makes objects smaller and access a little quicker.

With compiled code or `numpy`, arrays of fixed-size numbers sit side by side in memory, and
the processor likes that.

Read the profile, form *one* theory, change *one* thing, check bench, measure.

## 9.3 Fixed-size integers and arrays

This is the step that uses the answer of 0.3 to the full.

- **Bitboards as `u64`** all the way through: the board, the attack tables, the hash. A single
  place that falls back to ordinary numbers costs more than ten that do not.
- **Arrays instead of lists** in the hottest tables.
- **`numpy` for wide work** such as a network layer, not for single numbers. One `numpy` call has
  a fixed price, so it must do a lot at once.

**Rule.** Every form of the engine must give the same bench.

## 9.4 The release files

**Repeat the comparison of 0.4** with the finished engine: PyInstaller against Nuitka, one file
against a folder, by size, start time and speed.

**The release workflow** of [0.7](00-repository.md#07-releases-from-a-tag) builds these files and
checks that every one prints the same bench. Write the notes for people who use the engine:
what is better, by how much, what they must change.

**Done when** releasing takes ten minutes and no courage.

## 9.5 Is it original? The similarity test

**Problem.** You wrote every line. But does it *play* like something else?

**Idea.** Give many engines the same thousands of positions and a tenth of a second each, and
count how often two choose the same move. Unrelated engines agree on a certain share simply
because good moves are good. Relatives agree clearly more.

A first reading of such a test on the development PC (2026-12-22): unrelated strong engines
agreed on 58.9% on average, versions of Stockfish with each other on 64 to 66%. Beast sees less
deep in the same time, so its numbers will be lower with everyone. Compare Beast's values with
each other, not with those.

**What to make of the number.** It is a sign, not a verdict. If one engine stands out, look at the
evaluation first.

**Done when** the README can say honestly where Beast's ideas come from.

## 9.6 The strong release, and what comes after

This is the version to send to the people who run rating lists. Before that: the whole ladder, a
long time control, a clean night of games, a README that a stranger understands.

And then? More data for the evaluation, another round of tuning, the other road of Phase 5. Read
your ledger from the beginning first. It is the best book about chess engines you will own,
because every page happened to you.

[Back to the plan](../PLAN.md)
