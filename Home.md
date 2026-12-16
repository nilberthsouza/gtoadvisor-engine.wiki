# GTOAdvisor Engine

Local poker simulation and solving engine, written in Rust. It is a **command-line program** with no
graphical interface: it reads one JSON request on stdin and writes one JSON message per line on
stdout (logs go to stderr). The graphical app lives in the separate `gtoadvisor` repository. Since 2026-12-16 it can run this
engine: its Analyze section builds a postflop request, asks for a size estimate, solves, stores the
result and compares two runs. It starts the program named in the `GTOADVISOR_ENGINE` environment
variable (or `gtoadvisor-engine` on the PATH) and talks to it only through the contract. Not
verified end to end yet: the owner still has to try it with a real build.

## Pages
- [Running the CLI](Running-the-CLI)
- [Postflop betting tree](Postflop-betting-tree)
- [Postflop solver](Postflop-solver)

## Status (2026-12-16)

| Milestone | State |
|---|---|
| M00 to M04: foundation, poker core, hand evaluation, equity, preflop model | done |
| M05: preflop solver (heads-up) | usable from the CLI, some gaps still tracked in issues |
| M06: postflop model | done ([PR 73](https://github.com/nilberthsouza/gtoadvisor-engine/pull/73), [PR 74](https://github.com/nilberthsouza/gtoadvisor-engine/pull/74)) |
| M07: postflop solver (heads-up) | done ([PR 77](https://github.com/nilberthsouza/gtoadvisor-engine/pull/77)) |
| M08: optimisation | done ([PR 78](https://github.com/nilberthsouza/gtoadvisor-engine/pull/78)) |
| M09: resumable jobs | not started; the app waits for it to re-attach to jobs, pause, resume and really cancel (`status`, `pause`, `resume`, `cancel` are not implemented) |

The reference documentation is in the repository's `docs/` folder and `feature-log/FEATURES.md`.
A finished run is not a converged solution, and equity is not GTO.

## Memory on weaker machines (planned)
Solving a flop spot can need several GB. 32-bit storage is done (M07); 16-bit storage and card
buckets are done (M08), see [Postflop solver](Postflop-solver). Still open, only if needed:
paging to disk ([issue 76](https://github.com/nilberthsouza/gtoadvisor-engine/issues/76)). It does
not affect development of the engine. Details: `docs/SIMULATION_ROADMAP.md`
([PR 75](https://github.com/nilberthsouza/gtoadvisor-engine/pull/75)).
