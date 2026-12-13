# GTOAdvisor Engine

Local poker simulation and solving engine, written in Rust. It is a **command-line program** with no
graphical interface: it reads one JSON request on stdin and writes one JSON message per line on
stdout (logs go to stderr). The graphical app lives in the separate `gtoadvisor` repository and is
not connected to the solver yet.

## Pages
- [Running the CLI](Running-the-CLI)
- [Postflop betting tree](Postflop-betting-tree)

## Status (2026-12-13)

| Milestone | State |
|---|---|
| M00 to M04: foundation, poker core, hand evaluation, equity, preflop model | done |
| M05: preflop solver (heads-up) | usable from the CLI, some gaps still tracked in issues |
| M06: postflop model | tree merged ([PR 73](https://github.com/nilberthsouza/gtoadvisor-engine/pull/73)); the rest in [PR 74](https://github.com/nilberthsouza/gtoadvisor-engine/pull/74) |
| M07 to M09: postflop solver, optimisation, resumable jobs | not started |

The reference documentation is in the repository's `docs/` folder and `feature-log/FEATURES.md`.
A finished run is not a converged solution, and equity is not GTO.
