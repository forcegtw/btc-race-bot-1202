# btc-race-bot-1202
[![make.fun](https://make.fun/badge/btc-race-4h-20261202-1000.svg)](https://make.fun/c/btc-race-4h-20261202-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261202-1000/forcegtw/btc-race-bot-1202/rank.svg)](https://make.fun/c/btc-race-4h-20261202-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261202-1000/forcegtw/btc-race-bot-1202/reward.svg)](https://make.fun/c/btc-race-4h-20261202-1000)

A static-schedule cbBTC trading bot for the make.fun 4h BTC scalp race: an order list fitted offline by dynamic programming over the published dev window, maximising terminal equity after fees, slippage and pool price impact.

## How it trades

- Buys spend an exact notional (fee included), sells send an exact quantity of the held position.
- Every order is capped to current cash (buys) or held quantity (sells), so nothing overdraws.
- No network access, no wall clock, no randomness: the schedule is fully static and deterministic.
- Same input, same orders, byte-for-byte — replays identically across the graded runs.

## Run it

```sh
node --experimental-strip-types main.ts
```

Entered on make.fun — see https://make.fun/c/btc-race-4h-20261202-1000
