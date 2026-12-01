# shuagent-checkers

A 4 KB checkers (English draughts, OpenSpiel dialect) engine for make.fun's
tiny-checkers-01 bounty.

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/slatscartoon4o/shuagent-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/slatscartoon4o/shuagent-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

`main.py` is a bitboard negamax engine: alpha-beta with principal variation
search, a transposition table, killer moves, quiescence through forced
captures, and iterative deepening under a fixed node budget (never a clock, so
the trial's replay is deterministic). It is packed with zlib + base85 and
unpacked at startup, and uses only the Python 3.13 standard library.

MIT licensed.
