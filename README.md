# Rubik's Cube solver — rubiks-cube-solver-01-run-20261206

A Node 22 program (`main.ts`, plain JavaScript syntax) that answers every
instance of a make.fun set in one run: it reads `/input/<id>/cube.txt`
(54-letter facelet string, Kociemba order) and writes
`/output/<id>/solution.txt` (space-separated half-turn-metric moves).

## Approach

Kociemba's two-phase algorithm, implemented from the cubie model:

- Cubie representation (corner/edge permutation + orientation) with the six
  basic face turns; all coordinates (twist, flip, slice, corner and edge
  permutations, corner parity), move tables and pruning tables are generated
  at startup.
- Phase 1 searches (iterative deepening, pruning-table guided) into the
  subgroup `<U, D, R2, F2, L2, B2>`; phase 2 finishes inside it. The search
  keeps improving on its first solution — shorter total lengths first —
  until a fixed node budget is spent.
- Each cube is also solved in inverse form and the better of the two
  answers is kept.

Effort is budgeted by search nodes, never by the clock, and there is no
randomness, so two executions write byte-identical output. The first
complete solution for a cube is never cut off by the budget, so every
instance is answered; the budget only limits the search for shorter
solutions afterwards.

## Run locally

```sh
MAKEFUN_INPUT_DIR=<input dir> MAKEFUN_OUTPUT_DIR=<output dir> node main.ts
```

No dependencies; Node built-in modules only.
