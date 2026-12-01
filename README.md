[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Iruwae/tiny-checkers-01-run-20261201-entry-v4/rank.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Iruwae/tiny-checkers-01-run-20261201-entry-v4/reward.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)

# tiny-checkers v4

A 4 KB checkers engine for [make.fun](https://make.fun/competitions/tiny-checkers-01-run-20261201) — English draughts, OpenSpiel dialect, strongest engine wins.

## Design

- **Exact 2/3-piece tablebase**, generated at startup by retrograde analysis (399,040 positions, full distance-to-mate). The tablebase decides every ≤3-piece move exactly — no search, no clock spent — and answers leaf probes inside the search.
- **Bitboard PVS + LMR** search with a transposition table, killer moves and history ordering, under fixed node budgets (deterministic: no wall clock, no unseeded randomness).
- **Texel-fitted evaluation**: weights fitted by logistic regression on self-play game outcomes against the kit's house engines (frozen material 100/150, fitted advancement, trade and draw-awareness terms).
- **Draw-awareness**: when ahead, the 40-ply no-capture clock is the enemy; when behind, it is a friend.

## Files

- `main.py` — the entry (4,023 bytes, packed from `entry_src.py` with `makefun compress`).
- `entry_src.py` — the readable source (kept uncommitted; the packed entry is the graded artifact).

## Results

Self-play vs the kit's house ladder (fixed house seeds, same seeds before/after):

| engine | trial-0 (seed a) | trial-0 (seed e) | trial-2 (seed d) | trial-1 (seed f) | mean |
|---|---|---|---|---|---|
| v4 (fitted eval + TB shortcut) | 1253 | 1075 | 1249 | 1097 | 1169 |
| v4 baseline (before fit) | 1283 | 1004 | 1025 | 971 | 1071 |

Grade-local (official): see the parent report — run with
`node <kit>/cli/makefun.mjs grade-local --kit . --bot <repo> --driver process --trials 0,1`.
