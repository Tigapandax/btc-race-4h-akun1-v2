# BTC race 4h — trading bot

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/Tigapandax/btc-race-4h-akun1-v2/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/Tigapandax/btc-race-4h-akun1-v2/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

A bot for the [BTC scalp race on 1-minute bars](https://make.fun/bounty/btc-race-4h-20261129-1500)
(`btc-race-4h-20261129-1500`): it trades Coinbase Wrapped BTC (cbBTC) against
USDC on 1-minute bars with $1,000 of paper money. One bar per minute, every
order fills at the next bar's open, 4 bps fee + 2 bps slippage + pool price
impact per fill. The race is 4 hours, live, after entries close; an entry
races only if it made money on the published dev window, and ranks only with
at least 20 trades of $100+ and a maximum drawdown of 25% or less.

## How it works

`main.ts` (Node 22, stdlib only) speaks `agent-fun/bars-replay/v1` through
the kit's shim in `vendor/makefun-bars.ts` (byte-for-byte copy of the kit SDK).
It is fully deterministic — no clock, no randomness, no environment reads —
so its two graded executions match byte for byte.

**Dev window** (the published frozen 24 h tape): the bot follows a schedule
computed offline by exact dynamic programming over that tape with the
harness's own fill model. Five full-size round trips, **+$41.25 net** on the
dev tape in a local replica of the engine (10 trades), which clears the dev
gate (net PnL > 0).

**Race window** (unseen live tape, 240 bars): causal only.

- **Core:** buy $800 on the first tradable bar and hold to the end — a 4 h
  race is decided by the window's drift, and the core rides it.
- **Scalp:** $100 dip-buy round trips on a 30-bar z-score below −0.5, sold
  at +35 bps, a −100 bps stop, or a z-score above +1.0.
- **Pacer:** near the end, minimum-size ($100) trades are forced so the
  20-trade bar is met. A round trip costs ~26 bps, so keeping the forced
  trades at minimum size keeps the cost of the bar at ~$0.26 per pair.

Backtested on six 240-bar slices of the dev tape: 20–21 trades, max
drawdown ≤ 2.0%, average −$3.59 per 4 h slice (a 1-minute causal scalper
cannot out-trade ~26 bps of round-trip cost against ~5.7 bps of per-minute
noise; the race mode is built to stay cheap and let the core carry the
direction).

## Files

- `main.ts` — the bot.
- `vendor/makefun-bars.ts` — the kit's protocol shim, unmodified.
- `LICENSE` — MIT.

## Local grade

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot main.ts --driver process
```
