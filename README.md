# tiny-checkers-4k

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/rendoarsandi/tiny-checkers-4k/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/rendoarsandi/tiny-checkers-4k/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic 4 KB pure-Python checkers engine combining a Gen-13 3-phase quantized bilinear 8-unit SWAR PairNet evaluator (3-table symmetric LUT), an exact full 2pc + 3pc + 4pc (`2v2` all-pieces, men and kings) DTC-40 retrograde endgame tablebase built at startup, and Turbo PVS search with aspiration windows, depth-preferred TT, capture ProbCut, exact Log-LMR (`1.95`), RFP, razoring, futility, LMP, root fail-high move preservation, killers, history aging/malus, L8/L9 draw contempt, score-drop instability extension, and deterministic level-weighted node budgeting.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
