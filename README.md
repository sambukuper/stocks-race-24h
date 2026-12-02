# stocks-race-24h

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/sambukuper/stocks-race-24h/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/sambukuper/stocks-race-24h/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

Equal-weight xStocks basket bot (NVDAX, QQQX, SPYX, TSLAX) for make.fun's 24-hour tokenized-stock race: holds all four assets at equal weight, rebalances toward equal weights every 10 bars, and trims $5 of the largest position every 60 bars. Local dev grade: net PnL +$1.70 over 80 trades, max drawdown 1.48%.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=1wc9j81q&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>

## Strategy

Three rules, nothing else:

1. **Core: equal-weight basket, bought once.** On the first batch the bot spends all its cash, a quarter into each of the four xStocks, and holds them. The dev window's drift is the only robust profit source on it: 1-minute moves average 0.4-5 bps against a ~42 bps full-size round trip (10 bps fee, 5 bps slippage, ~6 bps impact), and every active signal tested offline on the dev window (trailing momentum rotation at 60-720 bar lookbacks, EMA cross, RSI/Bollinger mean reversion, dip-buying) lost money, most of it to fees. The house momentum baseline loses $36.40 and ema-cross loses $64.77 on the same window, while the equal-weight basket makes $1.96.
2. **Rebalance: every 10 bars toward equal weights.** Whenever an asset's value has drifted at least $1 from a quarter of equity, the bot trades it back toward the target. At that cadence the dev window yields 37 rebalance trades for about $0.05 of extra fees; $1 is the smallest trade the replay accepts, so the bot trades the drift itself instead of churning size.
3. **Heartbeat: a $5 trim of the largest position every 60 bars.** The rebalance alone yields 12 trades on the dev window's quiet second half, and a quiet race day could leave it under the 20-trade guardrail, so the scheduled trim adds 24 legs for about $0.36 of cost. The next rebalance (at most 10 bars later) buys the proceeds back into the most underweight asset, usually the trimmed one. Trims stop after bar 1380 so every trim gets its buy-back.

All decisions use integer arithmetic on micro-USDC (BigInt); there is no randomness, no wall clock, no floating point, and no network. The kit SDK shim is vendored byte-for-byte under `vendor/`.

## Dev-window grade (local, `--driver process`)

Run from the kit directory:

```
node cli/makefun.mjs grade-local --kit . --bot <this repository> --driver process
```

Measured: net PnL +1.699206 USDC, 80 trades over 4 symbols, max drawdown 0.014812997, 0 rejected, guardrails met, L1 regrade reproduced byte for byte.

## Honest limits

- The race window is 24 hours of unseen prices: the dev grade decides only whether this bot races, never where it places. Races are largely luck: the previous 24-hour BTC race was won with 2 trades and +$38.27, and its dev-phase winner did not win the final.
- If the race window drifts down, this bot loses money with it. It bets, deliberately, that staying invested beats paying round-trip costs to dodge moves no tested rule can time.
- Net PnL at 2x fees is -$0.57 on the dev window: the margin is the drift, and it is thin. The design keeps its costs at about $2.27 of fees on the dev window, against $3.97 of gross drift captured.
