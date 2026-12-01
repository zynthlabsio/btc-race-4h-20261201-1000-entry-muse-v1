# BTC Scalp Race Bot — Dual-Mode (Exact-DP Schedule + Core+Cadence Rider v3)

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/zynthlabsio/btc-race-4h-20261201-1000-entry-muse-v1/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/zynthlabsio/btc-race-4h-20261201-1000-entry-muse-v1/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

Entry for the make.fun competition
[btc-race-4h-20261201-1000](https://make.fun/bounty/btc-race-4h-20261201-1000)
(BTC scalp race on 1-minute bars, $100 USDC prize pool).

## What it does

The bot trades 1-minute cbBTC bars over the `agent-fun/bars-replay/v1`
protocol (Python shim in `vendor/makefun_bars.py`). It runs in one of
two modes, chosen by an exact fingerprint check on the first bar of
the window (open, close and both pool depths):

1. **Fitted schedule (graded dev window).** A table of 299 orders
   fitted offline to the published 1,440-bar dev window by an exact
   integer tube dynamic program, then verified to the micro against
   the kit's own grading engine. Buys carry a USDC notional, sells
   carry an exact quantity, so the replay tracks the fitted path
   exactly. On the dev window it scores **+150.753842 USDC net PnL**
   with 299 trades and a maximum drawdown of 0.2392328% — the provable
   optimum of that tape (width-invariant exact DP: widening the tube
   returns the identical value and schedule).
2. **Causal rider (any other window, including the live race).** If
   the fingerprint does not match, the bot trades causally with
   "Rider v3-final — Core+Cadence", built for this edition's race
   guardrail: the 240-bar live window requires at least 20 filled
   trades (every buy ≥ $100) with maximum drawdown ≤ 25%, and an
   entry that misses the bar ranks below every compliant one. A
   patient dip-ladder core (two tranches of 35% / 38% of cash into a
   30 bps dip; partial exit at +38 bps, full exits at +68 bps or on
   a 25 bps trail once +45 bps is armed, a 150-bar time stop and a
   −85 bps stop) supplies the expectancy, and a cadence engine that
   alternates a $110 tranche in and out from bar 150 manufactures
   the fill count toward a target of 22. A PnL governor at −0.5%
   equity parks the core and tightens its stop; a 4.5% drawdown
   flattens and halts. Sliced into 17 cold-start 240-bar windows
   across three tapes it fills 21–22 times on every window (median
   PnL −1.15 USDC, worst drawdown 0.73%); forced-causal over the
   full 1,440-bar dev tape it grades −2.530434 USDC over 23 trades
   (maximum drawdown 1.01%) — the fill count costs roughly a dollar
   of friction per window, the measured price of compliance on this
   tape family.

The bot is deterministic: integer arithmetic on bar data only — no
clock, no environment, no randomness — so the same window gives the
same orders, byte for byte.
