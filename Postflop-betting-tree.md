# Postflop betting tree

`game_tree::build_postflop_tree(&PostflopConfig)` lists every betting line of a heads-up spot that
starts on the flop, turn or river. It holds no strategy and no hands. The CLI exposes it only as a
dry run. Added in [PR 73](https://github.com/nilberthsouza/gtoadvisor-engine/pull/73).

## Configuration
Nothing is defaulted.

| Field | Meaning |
|---|---|
| `street`, `board` | flop, turn or river with 3, 4 or 5 cards |
| `pot`, `big_blind` | in chips (1000 chips = 1 bb) |
| `oop`, `ip` | position and stack; `oop` acts first on every street |
| `previous_aggressor` | who made the last bet or raise before the spot, if anyone |
| `streets` | one entry per street up to the river: betting for each player and `allow_donk` |
| `rake` | percent, cap and no-flop-no-drop |
| `max_nodes` | larger trees are refused |

Sizes and raise caps can differ by street, player and raise depth (see `docs/BETTING_MODEL.md`).

## Nodes and paths
- `Decision`: a player acts.
- `Chance`: the turn or river is dealt. One node stands for every card, because the betting does
  not depend on which card comes, so the tree stays small.
- `Terminal`: `Fold { winner }` or `Showdown`.

A spot is addressed by a path of actions and cards:

```rust
let id = tree.find(&[
    Step::Action(Action::Check),
    Step::Action(Action::Check),
    Step::Deal("Kd".parse()?),
]);
```

`find` returns `None` for an action that is not offered or a card already on the board. A solver
will still need separate strategies for each run-out.

## Money
- A called all-in before the river ends in a showdown leaf.
- An uncalled bet is returned before rake, also after a fold.
- `payoffs(winner)` is relative to the start of the spot: the winner takes the pot less rake, a tie
  halves it, and each player loses what they added.

## Around the tree (PR 74)
- Equivalent turn and river cards are collapsed by suit isomorphism; a seeded sample can be drawn.
- OOP and IP ranges have the board removed and are updated card by card.
- Optional rules add all-in at low stack-to-pot ratios and merge close sizes.
- Presets: single raised, 3-bet and 4-bet pots, and small, standard, large and geometric sizing.
- A `dry_run` request gives a canonical form, a hash and a size and memory estimate.

## Not there yet
Nothing is solved postflop (milestone 7). The memory figure is an upper bound and has not been
compared with a real solve.

## How it was checked
14 tests: trees counted by hand (river 9 nodes, flop 117 with half-pot bets and no raises), run-out
addressing, all-in, donk rule, payoffs with rake, chip conservation over 200 random configurations
and refusal of invalid configurations.
