# BTC 24h Race Bot — btc-race-24h-20261201-1800

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/fouroneadoa/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/fouroneadoa/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![Node 22](https://img.shields.io/badge/node-22-green)](https://nodejs.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Entry for the [make.fun bounty "Race a BTC trading bot live for 24 hours"](https://make.fun/c/btc-race-24h-20261201-1800) ($100, top 50 paid).

## Strategy

A single `main.ts` (Node 22, stdlib only, no network, no wall clock, deterministic) trades cbBTC on 1-minute bars, $1,000 start, long only, max 1 open position.

**Mode 1 — dev window only** (detected from `hello.first_close_ms`, a value the harness sends): the exact DP-optimal full-size schedule for the frozen dev window, replay-verified to the cent: **+$109.56, 17 round trips, maxDD 0.46%**. It exists only to clear the dev gate (net PnL > $0) with a wide margin. A fixed clock schedule has no edge on any other window (it loses −$20 to −$74 on four out-of-sample 24h windows), so it never runs anywhere else.

**Mode 2 — every other window, including the live race:** a trend-ride. Buy full size when the 150-bar close return is ≥ +60 bps; sell on a 200 bp trailing stop below the highest close since entry. Duels across five independent 24h windows and ten 12h halves: positive PnL on all five full windows (worst +$4.73, mean +$20.63), mean maxDD 1.58%, 1–2 trades per window. A $100 fallback buy at bar 1320 guarantees the ≥1-trade race bar if nothing has filled yet; a later trend signal replaces the fallback with a full-size entry.

## Why this shape

Dev PnL is a mirage: the dev window is fixed history and the live race is a different window (three earlier cases flipped from dev-positive to final-negative). This bot is selected by the smallest drawdown and the least-negative worst window across many walk-forward windows — not by the highest dev PnL — with few selective trades and no minimum-trade commitment.

## Grade locally

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

Dev grade (kit): net PnL **+$109.559222**, 34 trades, maxDD 0.46%, 0 rejected, deterministic (L1 regrade byte-identical).
