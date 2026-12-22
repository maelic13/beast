# Phase 3: Measuring strength

From here on, the hard part is no longer writing ideas down. It is knowing
whether they helped. Most changes to an engine are worth a few Elo or nothing, and
many that *must* help do not. People who skip this phase spend a year adding
features and end up with a slower engine of the same strength.

[Back to the plan](../PLAN.md)

## 3.1 What each number can tell you

| Number | What it proves | What it does not |
|---|---|---|
| Perft count | The rules are right | Anything about playing |
| Bench count, unchanged | You did not change the chess | That it is good |
| Positions per second | It is faster | That it is stronger |
| Positions needed for a depth | The tree is smaller | That nothing important was cut away |
| Puzzles solved | It sees tactics | It plays well |
| Fit error | The numbers match the data | The data describe your games |
| **Games** | **Strength**, in those conditions | Strength in very different conditions |

The other numbers are for finding out *why*, and for catching mistakes early.
Reaching depth 14 instead of 12 feels great and can lose Elo.

**In Python.** Speed is worth even more at this level. Hydra, another Python engine, gained 185 ± 31 Elo in
its own test from running twice as fast. A slow idea is punished hard.

## 3.2 The first match

**Idea.** Two engines, many games, fair conditions. The match runner starts both
programs, gives them the same openings with both colours, watches the clocks and
counts.

```powershell
tools\bin\colosseum-cli.exe match new.exe old.exe --games 200 --a-base-ms 8000 --a-increment-ms 80 --b-base-ms 8000 --b-increment-ms 80 --book D:\chess\books\UHO_Lichess_4852_v1.epd --book-order random --concurrency 14 --dir local\results\first-match
```

That is 8 seconds a side plus 0.08 per move, 14 games at once on 16 cores. Add
`--dry-run` first to see what would be run.

**Pitfalls.**
- *The stale binary.* You compile, test, and discover the file was from
  yesterday. Copy each test engine to its own name with the commit in it, and
  check its bench number before the match.
- *A busy computer.* A build or a browser video during the match takes time from
  one engine. Leave the PC alone.
- *Losses on time or crashes* are bugs. Fix them before believing the score.

**Do this once: play an engine against itself.** The result should be near 50%,
and it will not be exactly 50%. Look at how far off it is after 50, 200 and 1,000
games. That is your feeling for luck, and nothing teaches it better.

**In Python.** Always compare plain with plain, or compiled with compiled, on the same Python version. For
changes that do not affect speed, a fixed number of positions per move (`--a-nodes`,
`--b-nodes`) is not disturbed by a busy computer. Confirm with a clock.

**Done when** you have seen the self-match and the 4.0.0 against 3.3.3 match.

## 3.3 Elo, error bars and the SPRT

**Elo** turns a score into a distance. Equal engines score 50%. A 10 Elo
advantage is about 51.4%, 100 Elo about 64%.

**Error bars** shrink slowly: to halve them you need four times the games.

```python
from math import log10, sqrt

def elo(score):
    return -400 * log10(1 / score - 1)

for games in (200, 1000, 5000, 20000):
    score, draws = 0.51, 0.40
    spread = sqrt((score * (1 - score) - draws / 4) / games)
    low, high = elo(score - 1.96 * spread), elo(score + 1.96 * spread)
    print(f"{games:6} games: {elo(score):.0f} Elo, probably between {low:.0f} and {high:.0f}")
```

```text
   200 games: 7 Elo, probably between -30 and 44
  1000 games: 7 Elo, probably between -10 and 24
  5000 games: 7 Elo, probably between -1 and 14
 20000 games: 7 Elo, probably between 3 and 11
```

So 200 games cannot tell a good change from a bad one, unless it is worth 50 Elo.

**The SPRT** (sequential probability ratio test) answers a better question than
"how much?": *is this change better than nothing, yes or no?* You name two
hypotheses, for example "worth 0" and "worth 5". After every pair of games, the
test asks which of them explains the results better, and stops as soon as it is
sure enough. Clear cases end quickly; close ones take long.

**Choosing the two numbers.** Wide bounds decide fast and only notice big
changes. Narrow ones notice small changes and need tens of thousands of games.

| Situation | Bounds to start from |
|---|---|
| A big step: first table, null move, reductions | 0 and 10 |
| An ordinary feature | 0 and 5 |
| Fine tuning of a strong engine | 0 and 3 |
| "It is simpler, and I hope not worse" | -5 and 0 |

```powershell
tools\bin\colosseum-cli.exe sprt new.exe old.exe --max-pairs 5000 --model normalized --elo0 0 --elo1 10 --alpha 0.05 --beta 0.05 --a-base-ms 8000 --a-increment-ms 80 --b-base-ms 8000 --b-increment-ms 80 --book D:\chess\books\UHO_Lichess_4852_v1.epd --book-order random --concurrency 14 --dir local\results\BE-002
```

`normalized` means the Elo is measured in units of the match's own noise, so the
same bounds need about the same number of games whether draws are rare or common.

**Pitfalls.**
- Stopping because "it looks good now" is the classic self-deception. The first
  hundred games of a useless change often look wonderful.
- The Elo printed at the end of a passed SPRT is flattering, because it stopped
  at a good moment. Believe the yes, not the number.
- One in twenty useless changes passes. If you try twenty variations of one idea
  until one passes, you found luck.

## 3.4 Openings, pairs and time controls

**Openings.** Two deterministic engines from the start position repeat the same
game. A book gives variety. Play each opening twice with colours swapped, so an
unfair opening is unfair to both; that is why the runner counts in pairs. Slightly
*unbalanced* openings are useful between equal engines: they cause fewer draws
and so more information.

**Time control.** Faster games mean more of them. But some ideas only help at
depth, and a very fast control tests your clock handling instead. A good path: 8
seconds plus 0.08 while the engine is young; 3 plus 0.03 once it never loses on
time; a longer control now and then to confirm the big steps.

**Decide** your default and stick to it. Results at different controls cannot be
compared.

**In Python.** Games last as long as with a fast engine, so testing costs no more; the engine only sees
less deep. Keep 8 seconds plus 0.08, and do not go faster without a reason.

## 3.5 The experiment ledger

**Idea.** Before a match, write what you expect in [EXPERIMENTS.md](../EXPERIMENTS.md):
the change, why it should help, the bounds, and your guess. Afterwards, add the
result.

This sounds like bureaucracy. It is the fastest way to learn: after thirty entries
you know which of your instincts to trust. A failed idea with a written reason
also will not be tried again next spring.

When you are playing several matches a week, bring in the Python wrapper
([0.8](00-repository.md#08-a-local-tools-folder-that-git-never-sees)). It refuses
to start on a busy computer or with a binary whose bench does not match.

**Done when** the first match against 3.3.3 is entered, prediction first.

## 3.6 A ladder of opponents

**Problem.** Testing only against yourself can fool you: you learn to beat your
own weaknesses. Gains in self-play are also usually larger than against others.

**Idea.** At each checkpoint, play a *gauntlet*: your engine against several
others near its level.

```powershell
tools\bin\colosseum-cli.exe tournament run --format gauntlet --engine beast.exe --engine a.exe --engine b.exe --engine c.exe --cycles 50 --base-ms 8000 --increment-ms 80 --book D:\chess\books\UHO_Lichess_4852_v1.epd --book-order random --concurrency 14 --dir local\results\ladder-1
```

Use the same opponents again next time, dropping the weakest and adding stronger
ones as you climb.

**Pitfalls.** Numbers from public rating lists are measured on other computers at
other speeds. Use them to pick opponents, not to state your own rating.

**Done when** 4.0.0 has a place among engines you did not write.

[Next: the search](04-search.md)
