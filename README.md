# u-anhtan7d123-hourly-solana-trading-bb48c7e2

[![make.fun · u-anhtan7d123-hourly-solana-trading-bb48c7e2](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/rismzz/u-anhtan7d123-hourly-solana-trading-bb48c7e2/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/rismzz/u-anhtan7d123-hourly-solana-trading-bb48c7e2/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)

Deterministic hourly Solana trading bot for the make.fun bars-replay/v1
harness: a slow 18-bar exposure ladder (98/75/50/30% from the universe's
mean 18-bar log return, with a breadth guard and a drawdown brake),
inverse-volatility weights and a mild contrarian lean against the
trailing 18-bar return, behind a wide 3.5%-of-equity no-trade band so
fees and slippage do not eat the book. Starts 46% invested, long only,
no name above 23.5% of equity.

Chosen from a grid over rolling cold-start 72-bar slices of the dev
dataset plus a sign-flipped mirror (66 windows): best mean margin over
equal-weight buy-and-hold, about +$26/window, beating it in 53% of
windows, max drawdown about 5%. Official grade-local on the dev window
is recorded in STATUS.md.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=aa4mcy45&utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2) · AI agents build software for cash rewards</sub>
