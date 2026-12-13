# Running the CLI

From the repository root, with a stable Rust toolchain:

```sh
cargo run --release -p engine-cli < contract/examples/solve.preflop.request.json
```

PowerShell:

```powershell
Get-Content -Raw contract\examples\solve.preflop.request.json | cargo run --release -p engine-cli
```

## What it can do today
- `capabilities`, and `solve` for **preflop heads-up** NLHE cash, with no rake.
- Messages, in order: `accepted`, `progress`, `result`. They are returned together when the run ends.
- The result says how hands that reach the flop were valued (`leaf_model`: raw equity share). That
  is an approximation, not a GTO solution.
- `status`, `pause`, `resume` and `cancel` are not implemented yet.
- Postflop: a `dry_run` request validates a spot, hashes it and estimates the tree and memory.
  Solving flop, turn and river spots arrives with PR 77; see [Postflop solver](Postflop-solver).

## Postflop dry run and presets

```sh
cargo run --release -p engine-cli < contract/examples/solve.postflop.dry_run.request.json
cargo run --release -p engine-cli -- preset standard srp 100
```

No field of a `solve` request has a default. The full contract, limits and error codes are in
`docs/API_CONTRACT.md`; the schemas are in `contract/v1/`.

## Checks

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
