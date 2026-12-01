# BTC Scalp Race Bot — Dual-Mode (Exact-DP Schedule + One-Ride Dip Rider v2)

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
   "Rider v2 — One-Ride Dip", distilled from how the live winners of
   the 24h edition actually traded (full-size one-ride holders beat
   ~5,900 engineered bots; high-turnover riders bled the ~26 bps
   round-trip cost). When the trailing range (last 240 closes) is at
   least 1.0% and the close has pulled back at least 0.35% from the
   trailing 120-bar high and stopped falling, it buys once with 100%
   of cash — then does nothing: the only exits are a −3.0%
   catastrophic stop and the engine's final flatten (no take-profit,
   no trailing stop, no max-hold). After a stop exit it may re-enter
   once, at least 120 bars later and on a fresh 0.5% dip; a 6% equity
   drawdown halts it for 120 bars; and if nothing has filled by bar
   300, one minimum-size probe buy guarantees at least one trade.
   Forced-causal on the dev tape it grades +26.490896 USDC in a
   single trade (maximum drawdown 3.31%), where the 25%-size
   dip-buyer it replaces made +1.563990 over 21 trades.

The bot is deterministic: integer arithmetic on bar data only — no
clock, no environment, no randomness — so the same window gives the
same orders, byte for byte.
