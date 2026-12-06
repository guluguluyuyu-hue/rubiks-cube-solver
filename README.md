[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/guluguluyuyu-hue/rubiks-cube-solver/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/guluguluyuyu-hue/rubiks-cube-solver/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

# Rubik's Cube Solver — strengthened two-phase search

A Node 22 program that solves a set of 10 scrambled 3×3×3 cubes in one run,
as short as it can, inside a fixed deterministic work budget. It reads
`/input/<id>/cube.txt` (54-letter facelet strings) and writes
`/output/<id>/solution.txt` for each.

## Approach

Herbert Kociemba's two-phase algorithm, strengthened in four ways over the
house baseline (two-phase 1.0.0, which stops at its first solution of at most
22 moves):

1. **It keeps searching for shorter solutions.** Instead of stopping at the
   first solution, it continues until a fixed node budget is spent and keeps
   the shortest solution found.
2. **It starts phase 1 at the lower bound.** The phase-1 search begins at the
   pruning table's lower bound on the phase-1 distance (instead of depth 0),
   and prunes any branch whose depth plus its lower bound can no longer beat
   the best solution found.
3. **It solves every cube twice.** Once as given, and once as its inverse
   (the inverse cube's solution, inverted, solves the original). The two
   searches explore different phase-1/phase-2 structure, and the shorter
   answer is kept.
4. **All budgets are fixed node counts, never wall-clock time**, so two runs
   on the same set produce byte-identical output.

Move tables and pruning tables are derived at start-up from the cube's own
geometry; nothing is read from anywhere but this repository and `/input`.

## Results (practice set, kit scorer)

| | Score (of 1,000,000) | Avg. solution length |
|---|---|---|
| House baseline two-phase 1.0.0 | 585,405 | 21.7 moves |
| This entry | **698,131** | **19.2 moves** |

All 10 practice cubes solved; two runs produce byte-identical outputs; the
10-cube set finishes in ~11 s on the build machine (budget is 60 s). On a
fresh random set drawn with the kit generator's own rules, this entry scored
666,183 against the baseline's 567,795.

## Run it locally

```sh
# On the practice set (paths are the kit's; the program also accepts the
# MAKEFUN_INPUT_DIR / MAKEFUN_OUTPUT_DIR overrides used below):
mkdir -p out scores
MAKEFUN_INPUT_DIR=path/to/kit/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Score it locally

```sh
MAKEFUN_OUTPUT_DIR=out \
MAKEFUN_REFERENCE_DIR=path/to/kit/practice/reference \
MAKEFUN_SCORES_DIR=scores \
node path/to/kit/program/scorer/score.ts
cat scores/scores.json
```

## Files

- `main.ts` — the whole solver: cube model, coordinates, move/pruning tables,
  two-phase search, inverse search, driver. Node built-ins only.
- `LICENSE` — MIT.
- `.makefun/owner.json` — the payout wallet claim.
