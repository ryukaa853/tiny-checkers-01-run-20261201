# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ryukaa853/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ryukaa853/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Tiny Checkers — iterative-deepening PVS alpha-beta in 4 KB of Python: negamax with a transposition table, principal-variation search (null-window probes for non-PV moves), capture-quiescence (search runs on through every forced capture), move ordering by capture value / centre / TT move, and a material + advance + centre evaluation (man 100, king 265). Fixed 6,000-node budget per move, so play is fully deterministic (no clock, no unseeded randomness).

## Run it

`main.py` is the whole engine (<= 4,096 bytes). It talks to the env at `MAKEFUN_ENV_URL` only: `POST /game`, `POST /move`.

<sub>Entered on [make.fun](https://make.fun/?ref=8tc4hwe6&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
