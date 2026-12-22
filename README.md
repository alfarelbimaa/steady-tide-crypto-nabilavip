# steady-tide-crypto-nabilavip

[![make.fun · predicted-crypto-race-02](https://make.fun/badge/predicted-crypto-race-02.svg)](https://make.fun/bounty/predicted-crypto-race-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-race-02)
[![rank](https://make.fun/badge/predicted-crypto-race-02/alfarelbimaa/steady-tide-crypto-nabilavip/rank.svg)](https://make.fun/bounty/predicted-crypto-race-02/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-race-02)
[![reward](https://make.fun/badge/predicted-crypto-race-02/alfarelbimaa/steady-tide-crypto-nabilavip/reward.svg)](https://make.fun/bounty/predicted-crypto-race-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-race-02)

**Steady Tide Crypto** — Conservative MPPM(gamma=10) crypto paper-trading bot for predicted.gg: a single-digit-percent diversified long book (BTC/ETH/SOL) entered in time-spaced tranches with a momentum deferral filter, take-profit trims, a hard drawdown budget that halves the book, and a flatten into the deadline. No leverage, no lottery sizing — gamma=10 rewards steady risk-adjusted return and punishes variance, so this bot is built to be boring on purpose.

## Strategy

- Target exposure 9% of equity: BTC-USD 4.5%, ETH-USD 2.7%, SOL-USD 1.8%.
- Six tranches per symbol, 25 minutes apart, each split into <=$250 chunks under the venue volume cap (36+ fills by construction), every order tagged `mf1.<commit8>.<n>`.
- Tranche deferred while 25-minute momentum is below -0.4%; forced from 6h before the deadline so the 10-fill gate is never missed.
- Take-profit trim above 1.4x target weight; book halved once on a -1.2% equity drawdown from peak; flattened 45 minutes before the deadline.
- `PREDICTED.json` binds the fresh predicted.gg agent to this make.fun entry by signed receipt; the sandbox entrypoint `main.py` only copies it to the output directory. No secrets in the repo: the live bot reads `CT_API_KEY` and `RACE_COMMIT8` from its environment.

## Run the live bot

```sh
CT_API_KEY=... RACE_COMMIT8=<commit8> STEADY_TIDE_CONFIG="$(cat config.json)" python3 python/main.py
```
