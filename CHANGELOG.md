# Changelog

All notable changes to Beast are documented in this file. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Entries are written for
people who use the engine: short and plain.

A change is added under *Unreleased* when it lands. A release gives that section
its number and date. Versions marked *not published* were finished in the
repository, but had no release of their own.

## [Unreleased]

Nothing yet.

## [3.3.3] - 2026-04-29

### Changed

- The search runs in a thread instead of a separate process.
- Release builds use Python 3.13 and newer packages, and every built file is started
  and tested before it is published.

### Fixed

- Crash when there is no legal move, or when the game has ended by repetition.

## [3.3.2] - 2026-04-28

The first published release since 3.2.4. It includes 3.3.0 and 3.3.1.

### Added

- Executable for Windows on ARM.

### Fixed

- Version number of builds made on your own computer.

## [3.3.1] - 2026-03-26 - not published

### Fixed

- Version number of the engine.

## [3.3.0] - 2026-03-25 - not published

### Added

- The strongest neural network so far.
- Support for Python 3.12 and newer.

### Changed

- The network file is found more reliably, and a missing one is reported clearly.
- Better release builds.

### Removed

- Neural network training. It has moved to
  [net_trainer](https://github.com/maelic13/net_trainer).

## [3.2.4] - 2026-03-05

### Removed

- Executable for macOS on Intel processors.

### Fixed

- Classical evaluation: the bonuses for the king and for bishops.

## [3.2.3] - 2025-06-10

### Added

- Executable for macOS on Intel processors.

### Fixed

- The engine works on macOS again.
- Starting the installed package.

## [3.2.2] - 2025-06-08

Includes 3.2.1, which was not published.

### Added

- Executables for macOS and Linux on ARM.

### Fixed

- Versions of the required packages.

## [3.2.0] - 2025-05-21

### Added

- `Threads` option for the neural network evaluation.

### Changed

- The increment is now used when planning the time for a move.

### Fixed

- Repeated positions are handled correctly.
- Finished games are scored correctly.

## [3.1.0] - 2025-05-11

### Changed

- Checkmates are found faster.
- The final part of the search, which follows captures, has less influence on the score.

### Fixed

- Scores are always whole numbers.

## [3.0.2] - 2025-05-11

### Fixed

- The version of a neural network is read correctly from its file.
- File paths on Linux.

## [3.0.1] - 2025-05-11

### Added

- The best trained neural networks are included.
- Code for training new networks.
- Logo.

### Changed

- The search skips more moves that cannot matter.
- The project is a standard Python package that can be installed with `pip`.

## [2.1] - 2025-04-21

The classical and the neural network versions are one engine again.

### Added

- Neural networks are part of the repository.
- New installation script.
- Source code of the program that starts the engine as an executable.

### Changed

- Neural networks run on ONNX.

## [2.0] - 2023-08-12

The engine was written again from the beginning. It was published as two versions,
*Classical* and *Neural*.

### Added

- Support for a new kind of neural network, and for the best of the older ones.

### Changed

- Twice as fast.

## [1.5] - 2023-07-14

### Changed

- The classical evaluation is 25% faster.
- Better support for older neural networks.
- Types and explanations throughout the code.

## [1.1] - 2022-03-15

### Added

- A faster tool for turning PGN games into training data.
- The start of a new network training script.

### Changed

- The executable is built in a new, more reliable way.

### Removed

- The old programs for generating networks.

## [1.0] - 2020-11-15

### Added

- Scripts for setting up the environment and building the executable.

### Changed

- New project structure.
- Neural networks run on TensorFlow 2.

## 0.10 - 2019-05-28 - not published

### Added

- The final part of the search also looks at checks.
- Support for networks trained on 100,000 games.

### Changed

- The search stops going deeper once it has found a checkmate.

## 0.09 - 2019-05-06 - not published

### Added

- Captures are followed to the end before a position is judged (quiescence search).
- Captures that cannot matter are skipped (delta pruning).

### Changed

- The alpha-beta search was rewritten, and the engine is faster overall.
- In endgames with tablebases, the engine's own evaluation helps to choose the move.

### Fixed

- Draws by threefold repetition and by the fifty-move rule.

## 0.08 - 2019-04-20 - not published

### Added

- An evaluation that plays random moves.
- The code for training networks and preparing their data.

### Changed

- The neural network evaluation was rewritten and supports two kinds of networks.

## 0.07 - 2019-03-05 - not published

### Added

- Evaluation by a neural network, with two networks to choose from.
- Option to turn the quiescence search on or off.

### Changed

- The engine no longer names a move to ponder, because it does not ponder.

### Fixed

- Scores are given for the side to move instead of always for white.

## [0.06] - 2018-11-30

### Added

- Syzygy tablebases.
- Two more kinds of search, *Selective* and *FullPruned*.

### Changed

- New evaluation, clearly stronger in games against the previous version.

### Fixed

- The `stop` command.
- The reported number of positions and speed.
- Errors in the full and the pruned search.

## [0.05] - 2018-11-10

### Added

- Time management.
- All the important UCI commands.

### Changed

- New structure of the code.

## [0.04] - 2018-11-06

The first working version, with limited commands and a simple evaluation.

[Unreleased]: https://github.com/maelic13/beast/compare/v3.3.3...HEAD
[3.3.3]: https://github.com/maelic13/beast/compare/v3.3.2...v3.3.3
[3.3.2]: https://github.com/maelic13/beast/compare/v3.3.1...v3.3.2
[3.3.1]: https://github.com/maelic13/beast/compare/v3.3.0...v3.3.1
[3.3.0]: https://github.com/maelic13/beast/compare/v3.2.4...v3.3.0
[3.2.4]: https://github.com/maelic13/beast/compare/v3.2.3...v3.2.4
[3.2.3]: https://github.com/maelic13/beast/compare/v3.2.2...v3.2.3
[3.2.2]: https://github.com/maelic13/beast/compare/v3.2.0...v3.2.2
[3.2.0]: https://github.com/maelic13/beast/compare/v3.1.0...v3.2.0
[3.1.0]: https://github.com/maelic13/beast/compare/v3.0.2...v3.1.0
[3.0.2]: https://github.com/maelic13/beast/compare/v3.0.1...v3.0.2
[3.0.1]: https://github.com/maelic13/beast/compare/v2.1...v3.0.1
[2.1]: https://github.com/maelic13/beast/compare/v2.0...v2.1
[2.0]: https://github.com/maelic13/beast/compare/v1.5...v2.0
[1.5]: https://github.com/maelic13/beast/compare/v1.1...v1.5
[1.1]: https://github.com/maelic13/beast/compare/v1.0...v1.1
[1.0]: https://github.com/maelic13/beast/compare/v0.06...v1.0
[0.06]: https://github.com/maelic13/beast/compare/v0.05...v0.06
[0.05]: https://github.com/maelic13/beast/compare/v0.04...v0.05
[0.04]: https://github.com/maelic13/beast/releases/tag/v0.04
