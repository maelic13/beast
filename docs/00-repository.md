# Phase 0: Repository and tools

Before the first line of the new board, make the ground solid: a Python that works, an answer to
the question of speed, a good way to build the program, and a clean way of working. None of this
changes how the engine plays. It is a few evenings of work that saves weeks.

Every step in this guide has the same parts. **Problem** says why the step
exists. **Idea** explains it. **Options** lists the choices. **Pitfalls** are
mistakes others have made. **Decide** holds the questions that are yours.
**In Python** adds what is special about this language. **Done when** is the check.

[Back to the plan](../PLAN.md)

## 0.1 A Python that works again

**Problem.** Both environments, `.venv` and `.venv400`, point to
`C:\Program Files\Python313`, which is no longer installed. Nothing in them starts.

**Idea.** Pick one Python version, write it into `pyproject.toml`, make one new
environment, and delete the old ones.

```powershell
py -3.15 -m venv .venv
```

**Decide.** Which version? Newer is usually faster: in alternating runs on 2026-12-22, the source
of 3.3.3 searched 8,500 positions a second on 3.15, and the released file (Python 3.13) 6,700. But
check first that every package you need has a version for it. `onnxruntime`, which the network
evaluation uses, may be late.

**Done when** Beast starts from source in the new environment.

## 0.2 A clean start

**Problem.** Version 3.3.3 works, and nearly all of it will be replaced. How do you rebuild a house
while living in it?

**Options.**
- *Side by side*: the new board, search and evaluation grow in new modules, and the old engine
  keeps playing until the new one can take over (2.11). You always have something that runs.
- *From empty*: delete the engine code and start. Cleaner, and for some weeks nothing plays.

**What is worth keeping either way**: the separation of protocol and engine, the exchangeable
evaluations, and the smoke test in the release workflow, which starts the built file and asks it for
a move. That is a good idea many projects lack.

**Tidy up**: local leftovers such as `.venv400`, `build/` and an old `beast.spec`, and the 11 MB
network file `v1_model2.onnx` in the repository. Every clone downloads it. Could it be only a file of
the release?

**Done when** the choice is in the decision log.

## 0.3 The speed experiment: what can compiling give?

**Why so early?** The answer decides how to write the board. Code for plain Python and
code for a compiler look different, and changing later means writing it twice.

**Where the time goes.** Adding two numbers takes the processor less than a
nanosecond. Python needs tens of nanoseconds: it looks at what the objects are, finds
the right function, and makes a new object for the result. Bitboards suffer doubly,
because Python's numbers have no fixed size, so a 64-bit board is always an object in
memory and never simply a register.

**Two questions that are easily mixed up.** *How do I give someone a single file that runs?* is
packaging (0.4). *How do I make Python faster?* is compiling. Beast today does only the first:
PyInstaller puts a normal Python and your files into one package, which runs at normal speed.

**The options.** "Hydra" is another Python chess engine on this computer that has already
tried some of them.

| Option | What it does | What is known | Fits an engine? |
|---|---|---|---|
| Newer Python | Same code, newer interpreter | Beast 3.3.3: 27% faster on 3.15 than its released file, built with 3.13 | Always do it |
| Python's own JIT | Built into 3.15, switched on with `PYTHON_JIT=1` | Beast 3.3.3: 19% *slower* with it | Not now; try again with the next version |
| PyPy | Another Python that compiles while running | Hydra: 0.91 times plain Python, so *slower*. The large integers are the likely reason | No |
| **mypyc** | Turns modules with type hints into C | Hydra's log: **2.0 times** with ordinary `int`, worth +185 ± 31 Elo. Checked again against Python 3.15: only about **1.2 times**. Has fixed-size types such as `u64`, which Hydra did *not* use | **Yes, first choice** |
| **Cython** | Python with C types; can live in normal `.py` files | Can reach the speed of C where everything is typed. No figure from our own engines | Yes, second choice |
| Numba | Compiles number-crunching functions while running | A hobby engine reports 7,300 positions a second in Python and several million with Numba, for *move counting only* | Awkward: no normal classes, slow start, hard to package |
| Nuitka | Compiles a whole program and packages it | Its own figure is about 3 times, on a very old benchmark | Try it for packaging |
| C or Rust module called from Python | The hot part is not Python | As fast as you like | Against the purpose of Beast |

**Why two numbers for mypyc?** Hydra's log compared both forms on the Python of that
time. The check on 2026-12-22 set its released file (compiled for 3.14) against the same
source on 3.15: four short alternating runs, 1.1 to 1.3 times. Plain Python may have caught
up, or a short bench may not show everything. Either way the lesson is the same: compiling
code that still uses Python's own integers gives little. The untested hope is `u64`.

**The experiment.** Write one small kernel that resembles an engine: walk through the
bits of random 64-bit numbers, look up a table, shift, mask, and update a few fields of
an object, a million times. Twenty to forty lines. Then time the same work four ways:

1. plain Python;
2. compiled with mypyc, annotated with `int`;
3. compiled with mypyc, annotated with `u64`;
4. compiled with Cython, with `cython.ulonglong`.

```powershell
.venv\Scripts\python -m pip install mypy cython setuptools
.venv\Scripts\python -m mypyc kernel.py
```

You need a C compiler. Visual Studio is already installed on the development PC.

**How to read the result.**
- If 3 or 4 is about **ten times** plain Python or more, design the board for fixed-size
  integers from the first line. The ceiling moves up with it.
- If the best is two to four times, write clear, typed Python and compile it as a last
  step, as Hydra does.
- If it is less than two, do not compile at all. Stay with the newest Python and enjoy the
  simplicity.
- A kernel always flatters. Expect a whole engine to gain less.

**Pitfalls.**
- **`u64` behaves differently before and after compiling.** Compiled, it wraps around
  at 64 bits. Uncompiled, it is an ordinary Python number and keeps growing. A left
  shift or a multiplication then gives two different answers. Mask to 64 bits wherever
  a value can overflow, and run bench both ways: it must match.
- Different fixed-size types cannot be mixed in one expression without converting.
- Everything the hot path touches must be compiled. One uncompiled function in the
  middle, and values are packed into Python objects and unpacked again at each call.
- Compiled code cannot be patched by tests or changed while running. Develop in plain
  Python, compile to measure and to release.

**Done when** the four numbers are in the ledger and the decision log says how the board
will be written.

## 0.4 A better executable

**What is wrong with today's file.**
- *Size*: 32 MB, because `numpy` and `onnxruntime` are inside, even for people who use
  only the classical evaluation.
- *Start*: 0.7 to 0.9 seconds until `uciok`, against 0.3 from source. A one-file
  package unpacks itself into a temporary folder at every start.
- *Speed*: none gained.

**The recommended order.**

1. **Make the default engine free of heavy packages.** Import the network parts only
   when they are chosen, and leave them out of the standard file. This alone should
   make the file much smaller and the start faster.
2. **Compile the hot modules with mypyc** (or Cython, by the result of 0.3): board,
   moves, search, evaluation. Leave the UCI loop in plain Python.
3. **Package the compiled modules with PyInstaller**, as today. Hydra
   does this; its file is 10 MB and answers in 0.4 seconds.
4. **Then try Nuitka** on the same code and compare size, start and speed. Keep the
   winner, not both.

```powershell
.venv\Scripts\python -m PyInstaller --onefile --noupx --name beast src/beast_chess/main.py
.venv\Scripts\python -m nuitka --mode=onefile src/beast_chess/main.py
```

**Decide.** One file, or a folder in a zip? A folder starts faster because nothing is
unpacked. One file is friendlier.

**Pitfalls.**
- PyInstaller finds imports by reading Python source. It cannot look inside a compiled
  module, so what those import must be named by hand (`--hidden-import`).
- Files are built for one system and one Python version. Each platform needs its own
  build, as the GitHub workflow already does.
- One-file programs from small projects are sometimes flagged by virus scanners. That is
  usually the self-unpacking, not your code.
- **Prove which version is running.** It is easy to package the plain modules by accident
  and believe they are compiled. Let the engine say "compiled" or "plain" in its
  `uci` answer.

**Done when** a table in the ledger compares old and new file by size, start time and
positions per second, and bench gives the same number from source and from the file.

## 0.5 Automatic checks on every pull request

**Problem.** The current GitHub workflow runs only when a release is published.
That is the worst moment to learn that Linux does not start.

**Idea.** A second workflow, `CI`, runs for each pull request to `master` and again when you push to
it: `ruff` as today, a type checker, and the tests. Later it also runs perft (1.8) and compares
bench between systems (2.10).

**Types** deserve attention now. Compilers need them, and they find bugs before the engine runs. Run
`mypy` in strict mode on the engine's core.

**Decide.**
- Which systems? Windows and Linux is a good minimum, macOS at least before a release.
- Which Python versions? The one you release with is enough.
- If the engine is compiled: test both forms, plain and compiled.

**Pitfalls.** `Any` hides quietly, and turns fast compiled code back into slow code. And keep the usual
run to a few minutes; a check you wait twenty minutes for is a check you will skip.

**Done when** you have seen the check fail once on purpose and pass again.

## 0.6 The development cycle

**Problem.** Building a feature is messy: half-finished commits, wrong turns, fixes of
fixes. The history of the project should not be. And `master` should work on every
single day.

**Idea.** Do the messy part on a branch, and bring only the finished result to `master`
as one commit. Every step of this guide, or a small group of them, goes through the same
circle:

1. **Branch.** Start from a fresh `master` and name the branch after the work:
   `board-types`, `null-move`. (`beast_reborn` is fine as the first one, for these documents and
   the preparation.)
2. **Commit often.** Small commits, each one a thought that runs. Nobody will judge
   them. They are your undo button, and when a bug appears `git bisect` finds the commit
   that caused it.
3. **Test on the branch.** Unit tests and bench, and from Phase 3 on the match that
   decides whether the change stays. A failed idea ends here: note it in the ledger and
   delete the branch.
4. **Pull request.** Merge `master` into the branch if it has moved, push, open the pull
   request, and read your own change once from top to bottom as if someone else had
   written it. You will find something.
5. **Checks.** `CI` must be green (0.5).
6. **Squash-merge.** All commits of the branch become one commit on `master`, the branch
   is deleted, and the next one starts from there.

```powershell
git switch master
git pull
git switch -c null-move
# work, commit, work, commit
git push -u origin null-move
gh pr create --base master
gh pr merge --squash --delete-branch
```

**The message that stays.** The pull request's title and text become the commit on
`master`, so write them for the reader you will be in two years: what changed, why in two
or three lines, the match result if there was one, and the bench number.

```text
Add null-move pruning

If passing still keeps the score above beta, a real move would too.
Not tried in check, twice in a row, or with only pawns left.

8+0.08: +62 ± 15 Elo (1,040 games)
Bench: 4183920
```

(The numbers are made up.)

**Set up once on GitHub**, under *Settings*:
- *Pull requests*: allow only squash merging, take the pull request's title and
  description as the message, delete branches after merging. Beast already allows only
  squash merging and deletes branches, but it still builds the message from the single
  commits.
- *Rules* for `master`: no direct pushes, and `CI` must pass. It feels silly to forbid
  yourself something. It is there for the evening when you are tired.

**Decide.** How big is one branch? Something you can finish in days, not months. One step
of this guide is usually right; the board's first steps may go together.

**Pitfalls.**
- After a squash, the branch's own commits are not part of `master`. Continuing on the old
  branch creates conflicts with your own work. Always start a new one.
- A test engine for a match must come from a *committed* state, or nobody can ever build it
  again.
- Do not mix a clean-up with a change in play. Bench can then no longer tell you anything.

**Done when** one small change, for example the README's new logo, has gone through the
whole circle.

## 0.7 Releases from a tag

**Problem.** Today a release is written in GitHub's form, and only then the files are
built and smoke-tested. If one platform fails, a broken release is already public.

**Idea.** Turn it around. A release is a *tag* on `master`, such as `v4.0.0`. Pushing it
starts a workflow that checks everything, builds everything, tests every file, and
publishes only if all of it worked.

**How a release goes.**

1. Keep an *Unreleased* section at the top of `changelog.txt`. Each pull request that a
   user would notice adds a line. At release time the section gets its number and date.
2. A small release branch sets the version and closes the changelog. It
   goes through 0.6 like any other change.
3. Tag the merged commit and push the tag:

```powershell
git switch master
git pull
git tag v4.0.0
git push origin v4.0.0
```

4. The workflow checks that the tag matches the version, that the changelog has a section
   for it, and that the commit is on `master`. It builds each platform, starts each file,
   compares its bench, and publishes them with the changelog section as the text.
5. If something fails, nothing was published. Delete the tag, fix `master`, tag again.

**Rehearse it.** Let the same workflow run on pull requests too, building everything and
publishing nothing. Then the real release holds no surprises.

**Decide.** What do the numbers mean? A common habit: the first rises for a new
generation of the engine, the second for clear progress, the third for fixes. And what
does an unreleased build call itself? A name like `4.1.0-dev` keeps test files apart from
released ones.

**Pitfalls.**
- Never move a tag that people have already downloaded. Publish a new number instead.
- The version is written twice today, in `pyproject.toml` and in `constants.py`. Keep it in one
  place and read it from there. The `id name` answer and the tag must agree with it; let the
  workflow check that, not your memory.
- Bench arrives in 2.10. Until then, "starts and plays a legal move" is the test of a file.

**Done when** the workflow has built all files on a pull request without publishing. The
first real use is release 4.0.0 (2.11).

## 0.8 A local tools folder that Git never sees

**Problem.** Testing needs programs that are not part of the engine: a match
runner, an opening book, tuning scripts. They should not be in the repository.

**Idea.** Keep them in `tools/` inside the project folder, and ignore it
*locally*. Git has a private ignore file, `.git/info/exclude`, which works like
`.gitignore` but is never committed, so the repository does not even mention the
folder. One line is enough:

```text
/tools/
/local/
```

Copy what a step needs, when it needs it. The scripts are in `D:/code/rarog/tools`:

| Tool | What it does | First needed | Works as it is? |
|---|---|---|---|
| `tools/bin/colosseum-cli.exe` | Plays matches, runs SPRTs and tunes, measures speed | 0.9 | Yes. It runs any UCI engine |
| `UHO_Lichess_4852_v1.epd` | Opening book (in `D:/chess/books`) | 3.2 | Yes |
| `harness.py`, `colosseum.py`, `setup_tools.py`, `colosseum/`, `project.json` | Guard a match: refuse a stale binary or a busy computer, write a record | 3.5 | After editing `project.json` and giving each build its description file |
| `build_test.py` | Builds an engine and writes that description file | 3.5 | No. It calls a Rust build; it needs a version for the packaging of 0.4 |
| `spsa_surface.py`, `spsa_read.py` | Prepare and read a tuning run | 4.13 | Yes, with `harness.py` |
| `nps.py`, `nps_pool.py`, `nps_positions*` | Careful speed comparison | 9.1 | Only partly; for Beast a stopwatch script is enough |
| `datagen.py` | Self-play games for fitting | 5.3 | Yes, with `harness.py` |
| `similarity.py` and its positions | Measures how alike two engines play | 9.5 | With Beast added to its panel |

These scripts are tools, not engine, so an agent may adapt them. Start with the
match runner alone; the Python wrappers earn their place when you play more than
a few matches a week.

**Pitfalls.** What Git does not see, Git does not save. Back up `tools/` and your
results somewhere else.

**Done when** `git status` is clean with the tools in place, and
`tools\bin\colosseum-cli.exe engine inspect <beast.exe>` prints the
engine's name.

## 0.9 Opponents

**Problem.** "Better than yesterday" is easy to measure. "How good is it?" needs
other engines.

**Idea.** Collect a few UCI engines from weak to strong. You need only two or
three near your own level at any time: a match that ends 100 to 0 teaches
nothing. `D:/chess/engines` has Beast 3.3.3, which stays the first opponent, and
Hydra 1.5.0 as a well-developed Python engine to catch up with.

Check each candidate first: `colosseum-cli engine check <exe>` tests its
protocol, and twenty games show whether it loses on time.

**Done when** you have a handful of engines that pass the check and never lose on time.

## 0.10 Measure the starting strength

**Problem.** In a year you will want to say "it gained 900 Elo". Compared with what? The old version
should be measured once, properly, before anything changes.

**Idea.** Let 3.3.3 play a round robin with a few opponents, some weaker and some stronger, and
compute a rating for everyone. One engine's rating is held fixed (the *anchor*), so that the scale
stays the same next time.

**The opponents.** Few engines are this weak, so there are two kinds:

- *Stockfish with a brake.* `UCI_LimitStrength` and `UCI_Elo` make it play at a chosen level, from
  1320 upwards. Its makers calibrated that scale against the CCRL list, at a much slower time
  control. Two levels, 1320 and 1500, frame the engine.
- *Real weak engines.* In `D:/chess/engines/weak_engines`, ACE and ChessPuter pass the protocol check.
  NSVChess and Saruman do not answer in time, and the others there do not speak UCI.

```powershell
tools\bin\colosseum-cli.exe tournament run --format round-robin --engine D:/chess/engines/beast/beast-v3.3.3-windows-x64.exe --label beast-3.3.3 --rating 1500 --engine D:/chess/engines/weak_engines/ACE.exe --label ace --rating 1500 --engine D:/chess/engines/weak_engines/ChessPuter.exe --label chessputer --rating 1500 --engine D:/chess/engines/stockfish/stockfish-19-windows-x86-64-universal.exe --label sf-1320 --rating 1320 --engine D:/chess/engines/stockfish/stockfish-19-windows-x86-64-universal.exe --label sf-1500 --rating 1500 --anchor 4 --engine-option 4:UCI_LimitStrength=true --engine-option 4:UCI_Elo=1320 --engine-option 5:UCI_LimitStrength=true --engine-option 5:UCI_Elo=1500 --cycles 50 --base-ms 8000 --increment-ms 80 --book D:/chess/books/UHO_Lichess_4852_v1.epd --book-order random --concurrency 14 --dir local/results/BE-001
```

That is 10 pairings with 100 games each, 1,000 games, roughly 30 minutes on the development PC with
nothing else running. The runner prints the table with error margins at the end.

**A first trial** on 2026-12-22, 28 games a match, 8 seconds plus 0.08:

| 3.3.3 against | Score | Suggests about |
|---|---:|---:|
| Stockfish at 1320 | 10.5 of 28 | 1230 |

So **somewhere around 1200 to 1300** on Stockfish's scale, with an uncertainty of more than 100 either
way. One opponent and 28 games cannot say more; that is why this step asks for several.

**Pitfalls.**
- A braked Stockfish plays strong moves with sudden blunders in between, unlike any natural weak
  engine. Never rely on it alone.
- "1300" here is a place on *your* scale at *your* time control. It is not a CCRL rating. Only the
  distance between two of your own versions, measured the same way, is solid.
- Keep the exact file of 3.3.3 and write down its SHA-256. It will be needed for every later
  comparison.

**Decide.** Which engine is the anchor for good? `sf-1320` is a reasonable choice: the file never
changes. When the engine outgrows this group, add stronger opponents and keep some old ones, so that
the scales stay connected.

**Done when** [EXPERIMENTS.md](../EXPERIMENTS.md) has 3.3.3's rating with its error margin, the full
table, and the files used, and the *Opponents* table there is filled in.

## 0.11 Known bugs become tests

**Problem.** Version 3.3.3 has real bugs. The natural wish is to fix them before anything else.

**Why not to fix them.** Nearly all of this code is replaced in Phases 1 and 2, so a repair is work
that gets thrown away. It would also move the starting point just measured in 0.10. And the bugs do
not stop 3.3.3 from being a good first opponent: in 80 test games on 2026-12-22 it had
no loss on time, no illegal move and no crash. They show at the edges: in a chess program used by a
person, not in a match between engines.

**What is worth doing instead.** Write each bug down as a *conversation*: these lines go in, this
must come out. Such a test talks to the program from outside, so it does not care how the inside
looks. It fails today, and it still works when every line of the engine is new. The rewrite then has
a finish line: at 2.11 every one from Phases 1 and 2 passes.

**The list.** Everything here was seen by running 3.3.3, except where it says "from the code".

| Send | 3.3.3 does | It should | Solved in |
|---|---|---|---|
| A game in which a draw can be claimed (`g1f3 g8f6 f3g1 f6g8` twice), then `go depth 2` | Answers `bestmove 0000` | Play a legal move | 2.5 |
| `go wtime 0 btime 1000`, or a negative `wtime` | The search thread dies. No answer to this or any later `go` | Move at once | 2.1, 2.9 |
| `go movetime 2500`, `stop` after half a second, then `go movetime 6000` | The first timer still runs and ends the second search after 2 seconds | Each search has its own limit | 2.2, 2.9 |
| `go movetime 6000`, then `quit` | Closes only when the old timer ends, 5.5 seconds later | Close at once | 2.2 |
| `position` with an illegal move or a bad FEN; `position` or `setoption` alone | The program ends with an error | Report it and go on | 2.1 |
| `go nodes 500` | Ignores the limit and searches on | Stop after about 500 | 2.1 |
| `go infinite`, then `go depth 1`, then `stop` | Forgets the second `go` | Lose no command | 2.2 |
| `go wtime 5 btime 5` | Plays a random move without searching | Always finish depth 1 | 2.6, 2.9 |
| A mate in one, `go depth 3` | `cp 359999`, `360099`, `360199` by depth | `mate 1` each time | 2.5 |
| Any unknown command | An answer without `info string` | Silence, or `info string ...` | 2.1 |
| `SyzygyPath` with tables for up to 6 pieces, a position with 7 | Scored 0, a draw, even with a queen and three pawns more | No table, so use the evaluation | 8.4 |
| `Syzygy50MoveRule` set to `false`, a won ending | Scored 0, a draw | A win | 8.4 |
| Quiescence in check (from the code) | May "stand pat" | Search the ways out of check | 2.7 |
| Any error inside the search (from the code) | Taken for "time is up", because both are a `RuntimeError` | Be visible | 2.2 |
| Network evaluation (from the code) | Loads the network again for every move, before the clock starts | Load it once | 6 |

**The two tablebase bugs are the ones that cost real games**, because they make a won position look
like a draw. There is a way around the first without touching the code: set `SyzygyProbeLimit` to the
largest tables you have, 6 for example. For test matches, simply leave the tables off. If you keep the
present tablebase code beyond Phase 2, these two are the exception to the rule above: repair them
then.

**Options.** One script that starts the program, sends lines and checks the answers, or tests in the
project's own test framework. The second runs in `CI` by itself (0.5). Mark the failing ones as
*expected to fail* for now, so that `CI` stays green and tells you when one starts to pass.

**Pitfalls.** Give every wait a time limit, or the test for "never answers" never ends. And test what
matters, "one legal move within a second", not the exact text of a line.

**Decide.** Is there a reason to repair 3.3.3 after all? Only one would convince: people are using it and you
want to help them before 4.0.0 exists. Then fix the two tablebase bugs and the dying search thread,
nothing else, and keep the original file as the opponent.

**Done when** each line of the table is a test, all of them fail for the reason in the table, and you
have not changed the engine.

[Next: the board](01-board.md)
