# btc-race-4h-20261201-1000

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/zevabagus-spec/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/zevabagus-spec/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A core-and-scalp BTC trading bot: it trades cbBTC/USDC minute by minute on 1-minute on-chain bars, buying a $700 core (70% of the $1,000 start) on the first tradable bar and holding it to the end to capture the drift, while the remaining $300 funds up to three $100 dip-scalp tranches — each bought when the close sits at least 15 bps below its 20-bar mean and sold when it reverts to the mean or after 25 bars at most. A 120-bar trend filter blocks dip buys while the close is under its 120-bar mean, because dip-buying into a grinding downtrend was the biggest loser in backtesting; a pace booster watches the filled trade count and narrows the band and shortens the hold when the bot is behind the pace for 26 trades by bar 230, so the 20-trade guardrail holds even on a quiet race window. Long only, one position, standard library only, deterministic exact integer math for money — no network, no clock, no randomness. Why this shape: on the dev window the per-bar returns are near a random walk (7.5 bps stdev, lag-1 autocorrelation +0.11), single-bar moves over the ~26 bps round-trip cost happen 14 times in 1,440 bars, and every fast momentum baseline loses money to costs (EMA-cross −$74.32, ADX-momentum −$53.91, RSI-Bollinger −$13.57), while buy-and-hold makes +$25.32 — so the edge is in holding the drift and buying small reverting dips at minimum size, not in churning. Dev-window grade on the kit's frozen 24 hours (grade-local, process driver): net PnL +$10.19 on 70 trades, max drawdown 2.44%, no rejected orders, both executions identical. Across 61 rolling 240-bar windows the bot makes a median 29 trades (minimum 28, so the 20-trade guardrail holds on every window) with median net PnL +$0.90.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=pkrtjm47&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
