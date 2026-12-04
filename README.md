# tiny-checkers engine

From-scratch 8x8 English draughts engine (OpenSpiel dialect) for
make.fun bounty tiny-checkers-01-run-20261201.

Bitboard alpha-beta + transposition table + killer/history ordering,
piece-square eval, capture quiescence, iterative deepening with a
fixed 8000-node budget per move (deterministic, no clock, no randomness).

`main.py` is the engine (zlib+base85 packed to fit the 4096-byte limit);
it speaks the env protocol via `$MAKEFUN_ENV_URL` (`/game`, `/move`).

Local practice results (fixed house seed, trials 0-2): Elo 1185 / 1079 / 1144
(mean 1136). Beats depth-6 (1087), just below depth-8 (1235).
