# GTOAdvisor Engine

Local poker simulation and solving engine, written in Rust. It is a **command-line program** with no
graphical interface: it reads one JSON request on stdin and writes one JSON message per line on
stdout (logs go to stderr). The graphical app lives in the separate `gtoadvisor` repository and is
not connected to the solver yet.

## Pages
- [Running the CLI](Running-the-CLI)
- [Postflop betting tree](Postflop-betting-tree)
- [Postflop solver](Postflop-solver)

## Status (2026-12-13)

| Milestone | State |
|---|---|
| M00 to M04: foundation, poker core, hand evaluation, equity, preflop model | done |
| M05: preflop solver (heads-up) | usable from the CLI, some gaps still tracked in issues |
| M06: postflop model | done ([PR 73](https://github.com/nilberthsouza/gtoadvisor-engine/pull/73), [PR 74](https://github.com/nilberthsouza/gtoadvisor-engine/pull/74)) |
| M07: postflop solver (heads-up) | done ([PR 77](https://github.com/nilberthsouza/gtoadvisor-engine/pull/77)) |
| M08: optimisation | implemented, in review |
| M09: resumable jobs | not started |

The reference documentation is in the repository's `docs/` folder and `feature-log/FEATURES.md`.
A finished run is not a converged solution, and equity is not GTO.

## Memory on weaker machines (planned)
Solving a flop spot can need several GB. 32-bit storage is done (M07), 16-bit storage and card buckets are in review (M08); see
[Postflop solver](Postflop-solver). Still open: 
([issue 40](https://github.com/nilberthsouza/gtoadvisor-engine/issues/40)) and, only if needed,
paging to disk ([issue 76](https://github.com/nilberthsouza/gtoadvisor-engine/issues/76)). It does
not affect development of the engine. Details: `docs/SIMULATION_ROADMAP.md`
([PR 75](https://github.com/nilberthsouza/gtoadvisor-engine/pull/75)).
