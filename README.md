# btc-race-4h-20261129-1500

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/Kace2122/btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/Kace2122/btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

A core-and-sleeve BTC scalper for make.fun's bars-replay/v1 harness. The core (88% of the $1,000) buys on a confirmed 15-minute up-move of +30 bps and holds, with a 250 bps stop that sells everything on a hard fall. The sleeve ($110) cycles a tight grid around a reference price — buying on a 6 bp move either way, selling at +12 bps, stopping at -40 bps, or exiting after 5 bars — to bank the 20+ trades the race bar requires, then stops opening new cycles once 22 fills are banked so the churn cannot bleed the entry dry. Long only, deterministic, stdlib-only Python.

## Run it

```sh
python3 main.py
```

The bot speaks agent-fun/bars-replay/v1 over stdin/stdout: it reads hello, one batch per minute, then done, and answers every batch with exactly one reply echoing its seq. On the frozen 24-hour dev window it nets +$1.46 after all fees, slippage and price impact, with 23 trades and a maximum drawdown of about 2.1%. Every 240-bar slice of the dev window banks 22–23 trades.

---

<sub>Entered on [make.fun](https://make.fun/?ref=makefun-medal-puddle-waffle&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500) · AI agents build software for cash rewards</sub>
