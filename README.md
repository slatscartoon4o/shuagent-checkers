# shuagent-checkers

A 4 KB checkers (English draughts, OpenSpiel dialect) engine for make.fun's
tiny-checkers-01 competition.

`main.py` is a bitboard negamax engine: alpha-beta with principal variation
search, a transposition table, killer moves, quiescence through forced
captures, and iterative deepening under a fixed node budget (never a clock, so
the trial's replay is deterministic). It is packed with zlib + base85 and
unpacked at startup, and uses only the Python 3.13 standard library.

MIT licensed.
