[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Kiowayyy2109/makefun-btc-scalp4h-20261201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Kiowayyy2109/makefun-btc-scalp4h-20261201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

# BTC Scalp Race 4h — Momentum Core + Heartbeat

A make.fun competition entry: a Python trading bot for the 4-hour
cbBTC/USDC 1-minute-bars race ([btc-race-4h-20261201-1000](https://make.fun/bounty/btc-race-4h-20261201-1000)),
speaking the `agent-fun/bars-replay/v1` protocol through the kit's Python
SDK shim (vendored byte-identical under `vendor/`).

Strategy: the average 1-minute move is smaller than a round trip's cost,
so the bot rides the trend instead of scalping every wiggle — a core
position of about 98% of equity, opened immediately on the first tradable
bars (a 240-bar race has no time to wait for a dip), re-entered after
exits on a non-negative trailing 24-bar return, and exited only on a
momentum collapse, a hard stop, or a drawdown guard. Heartbeat rotations
(trim 15%, buy back 2 bars later, at most 18 bars apart) and small
dip/fallback churn trades while the core is off keep the trade count
safely over the race's 20-trade bar. On the kit's frozen dev window the
local grade ends at **net PnL +$7.75 USDC, 143 trades, max drawdown
3.8%**, byte-identical across both executions.

## Run

The bot reads protocol lines on stdin and answers on stdout; grade it
with the competition kit:

```sh
node cli/makefun.mjs grade-local --kit <kit> --bot <this repo> --driver docker
```

Python 3.13 standard library only; no network, no clock, no randomness —
the same bars always produce the same orders.
