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

**Searching fewer positions beats every rule below.**

**Rules of thumb for plain Python only.**
- Fewer steps win, not cheaper steps. One built-in call that does much beats ten clever lines.
- Calls are expensive. A tidy one-line helper can cost more than its content.
- Names cost. `self.board.pieces` is two lookups after `self`; keep it in a local variable
  inside a hot loop.
- Objects cost. Numbers and tuples are cheaper than instances.

**Rules of thumb for compiled Python.**
- The first question is always: where does a number still become a Python object? One variable without
  its fixed-size type is enough.
- Small clear functions are fine again. The C compiler removes the call.
- Python counts how many names refer to each object. Putting an *object* or an array into a local
  variable costs such a count, so the advice about names above can turn around: reading through
  `self.board` is often the cheaper way. Numbers in local variables are free.
- mypyc writes C that you can open and read. Look at the C of one hot function before you believe any
  rule, these included.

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

The types and the kind of array were chosen in 0.3 and used since Phase 1. This step looks for the places
that slipped through.

- **Bitboards as `u64`** all the way through: the board, the attack tables, the hash. A single
  place that falls back to ordinary numbers costs more than ten that do not.
- **No list, `dict`, tuple or new object** in anything that runs once per position or more.
- **`numpy` for wide work** such as a network layer, not for single numbers. One `numpy` call has
  a fixed price, so it must do a lot at once.

**Rule.** Every form of the engine must give the same bench.

## 9.4 The release files

**Repeat the checks of 0.4** with the finished engine: the file alone in an empty folder, the list of
DLLs, size, start time and speed. Try every feature in it once: threads, tablebases, pondering.

**The release workflow** of [0.7](00-repository.md#07-releases-from-a-tag) builds these files and
checks that every one prints the same bench. Write the notes for people who use the engine:
what is better, by how much, what they must change.

**Done when** releasing takes ten minutes and no courage.

## 9.5 The last stage of the build (optional)

**Problem.** The C compiler does not know which branches your engine takes, and mypyc checks things that
are always true.

**Two ideas.**
- **Learn from a run.** Build a version that counts what happens, let it play through bench, and build
  again with the counts. The compiler then puts the common path first. This is called *profile-guided
  optimisation*. On an Apple M4 Griffin's gain was between 9 and 28%.
- **Drop the bounds checks.** mypyc checks every array index. In Griffin that was 16% of all
  instructions. mypyc has no switch for it, so the C has to be edited before it is compiled.

**Pitfalls.**
- Without the checks a wrong index no longer stops the engine; it reads some other memory and plays
  on. Keep a build *with* checks and run all tests on it. Never use a negative index.
- Both only make sense when the engine is finished enough: they make every build slower and every bug
  harder to find.

**Done when** the bench is the same in every form, and the ledger says what each idea gave.

## 9.6 Is it original? The similarity test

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

## 9.7 The strong release, and what comes after

This is the version to send to the people who run rating lists. Before that: the whole ladder, a
long time control, a clean night of games, a README that a stranger understands.

And then? More data for the evaluation, another round of tuning, the other road of Phase 5. Read
your ledger from the beginning first. It is the best book about chess engines you will own,
because every page happened to you.

[Back to the plan](../PLAN.md)
