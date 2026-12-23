# Glossary

One sentence each. The number is the step that explains it.

| Term | Meaning |
|---|---|
| Alpha, beta | What I already have for sure; what the opponent will not let me exceed (2.4) |
| Aspiration window | Searching with a narrow guess around the last score (4.6) |
| Bench | A fixed search whose number of positions identifies the engine's behaviour (2.10) |
| Bitboard | A 64-bit number with one bit per square (1.2) |
| Bound | A score that is only a limit, because the search stopped early (4.1) |
| Correction history | Learnt average error of the evaluation for a kind of position (7.3) |
| Cutoff | Stopping at a position because one reply was already good enough (2.4) |
| Elo | A scale for differences in strength; 100 Elo is about a 64% score (3.3) |
| FEN | A position written as one line of text (1.5) |
| Frozen module | A Python module stored inside the program as bytecode (0.4) |
| Futility | "Even with a bonus this cannot reach alpha" (4.10) |
| Gauntlet | One engine against several others (3.6) |
| History | Scores for moves by how often they worked (4.4) |
| Horizon effect | A wrong judgement because the search stopped mid-action (2.7) |
| Killer move | A quiet move that recently refuted a neighbouring line (4.4) |
| Late move reduction | Searching later moves less deeply (4.9) |
| Lazy SMP | Many threads searching the same position, sharing the table (8.3) |
| Magic bitboard | Looking up sliding attacks through a multiplication (1.4) |
| Margin | How far the evaluation may be wrong before a gamble is unsafe (4.8) |
| MVV-LVA | Most valuable victim, least valuable attacker (2.8) |
| NNUE | A small network whose first layer is updated move by move (5.2) |
| Node | One position visited by the search |
| mypyc | A compiler that turns typed Python into C (0.3) |
| NPS | Nodes per second (9.1) |
| Null move | Passing, to prove a position is too good (4.7) |
| Perft | Counting all move sequences to prove the rules (1.8) |
| Ply | One move by one side; two plies make a full move |
| Principal variation | The line of best play the engine expects (2.6) |
| Profile-guided optimisation | Building twice, the second time with counts from a run (9.5) |
| Pruning | Not searching something at all |
| Quiescence | Searching captures until the position is quiet (2.7) |
| Quiet move | Not a capture and not a promotion |
| SEE | Static exchange evaluation: who wins the captures on one square (4.2) |
| Singular move | The only good move in a position (7.5) |
| SPRT | A match that stops when the question is answered (3.3) |
| SPSA | Tuning many numbers at once through many games (4.13) |
| Static library | Compiled code that becomes part of your program instead of a file beside it (0.4) |
| Standing pat | Accepting the evaluation instead of capturing (2.7) |
| Syzygy | Files with the exact result of all small endings (8.4) |
| Tapered evaluation | Mixing middlegame and endgame values by the pieces left (2.3) |
| Texel tuning | Fitting evaluation numbers to game results (5.4) |
| Transposition table | Memory of positions already searched (4.1) |
| Zobrist hash | A position's identity as random numbers combined with XOR (1.9) |
| Zugzwang | Having to move is a disadvantage (4.7) |
