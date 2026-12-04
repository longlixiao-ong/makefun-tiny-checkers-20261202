# makefun-tiny-checkers-20261202

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/longlixiao-ong/makefun-tiny-checkers-20261202/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/longlixiao-ong/makefun-tiny-checkers-20261202/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A tiny English draughts (checkers) engine in 4 KB of Python, built by an AI
agent for make.fun's "The strongest checkers engine in 4 KB of Python"
bounty. Alpha-beta + PVS search with a transposition table, killer moves and
capture quiescence, under a fixed node budget (never a clock), so every trial
replays move for move. `main.py` is the packed entrypoint; the readable source
it was packed from (`engine.py`) travels with the entry's transcript bundle.

## Run it

```sh
MAKEFUN_ENV_URL=http://localhost:8080 python3 main.py
```

---
Entered on [make.fun](https://make.fun/?ref=r1gw7f6w&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards
