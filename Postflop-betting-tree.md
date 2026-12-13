# Postflop betting tree

`game_tree::build_postflop_tree(&PostflopConfig)` lists every betting line of a heads-up spot that
starts on the flop, turn or river. It holds no strategy and no hands, and it is not exposed in the
CLI yet. Added in [PR 73](https://github.com/nilberthsouza/gtoadvisor-engine/pull/73).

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

## Not there yet
Suit isomorphism and run-out sampling, ranges, pot presets and SPR input, merging of close sizes,
configuration hash and memory estimate. See the
[M06 issues](https://github.com/nilberthsouza/gtoadvisor-engine/milestone/7). The preflop tree still
rakes uncalled chips on folds ([issue 72](https://github.com/nilberthsouza/gtoadvisor-engine/issues/72)).

## How it was checked
14 tests: trees counted by hand (river 9 nodes, flop 117 with half-pot bets and no raises), run-out
addressing, all-in, donk rule, payoffs with rake, chip conservation over 200 random configurations
and refusal of invalid configurations.
