# Postflop solver

Heads-up flop, turn and river spots ([PR 77](https://github.com/nilberthsouza/gtoadvisor-engine/pull/77)).

```sh
cargo run --release -p engine-cli < contract/examples/solve.postflop.request.json
```

- Algorithms `cfr`, `cfr_plus`, `dcfr` (default: it converged fastest in the benchmark).
- The result reports exploitability in bb and % of pot. It is `converged` only when the requested
  target is met.
- Ask for any node with `configuration.nodes`, for example
  `{"path": ["check", "check", "deal:Kc", "check"], "ev": true}`.
- `configuration.batch` solves a set of boards or sweeps stack, rake or bet sizes.
- Full run-outs, no pause or resume yet. Wide flop spots can take gigabytes and hours.
- Done (M08, merged): all cores by default (`threads`), 16-bit storage (`precision: compact`) and
  card buckets (`card_buckets`).

Design, verification and limits: `docs/POSTFLOP_SOLVER.md`.
