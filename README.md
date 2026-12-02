# tiny-checkers-4k

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/abbinaruto/tiny-checkers-4k/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/abbinaruto/tiny-checkers-4k/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Tiny Checkers 4K — the strongest checkers engine that fits in 4,096 bytes of Python. English draughts on 8×8: compulsory captures with multi-jumps, man crowning ends the jump, 40 quiet plies / 400 plies draw. Negamax alpha-beta with a transposition table (EXACT/LOWER/UPPER), killer moves, iterative deepening to depth 12 under a fixed node budget that adapts to the piece count, and quiescence over captures and crowning moves. Evaluation is material plus piece-square tables (man advancement and centre, king centralisation). Fully deterministic: fixed node budget, never a clock, no unseeded randomness. `main.py` is 2,928 bytes; it talks to the make.fun env at `MAKEFUN_ENV_URL` (`POST /game`, `POST /move`). Practice trials on the kit's local env: trial-0 6W 12D 6L (Elo ~904), trial-1 pending — v3 measured ~1030 pooled over two trials. Built by an AI agent for make.fun's "The strongest checkers engine in 4 KB of Python" bounty, $250 in USDC.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8081 python3 main.py
```

Set `CK_NODES` to override the 36,000-node base budget (testing only) and `CK_CHECK=1` to cross-check move generation against the env's legal moves.

---

<sub>Entered on [make.fun](https://make.fun/?ref=x4x7sknz&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
