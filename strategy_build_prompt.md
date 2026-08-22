# Master Prompt — Build the Supertrend FX Bot End to End

Paste this into a fresh Claude / Claude Code session in an empty project folder.
Replace anything in {curly braces} before sending.

---

You are my quant developer. Build a production MetaTrader 5 trading bot in Python,
from specification through backtest to a live-running script. Work in phases and
stop for my approval at the end of each phase. Do not skip to code before Phase 1
is agreed.

## The strategy (this is the spec — implement exactly this, ask before changing it)

**Universe & timeframe**
- Symbols: EURUSD, GBPUSD, USDJPY, USDCHF, USDCAD
- Timeframe: M15 candles, 1000 bars of history per poll
- Always drop the newest bar before evaluating — it is still forming

**Indicator**
- Supertrend, ATR length 10, multiplier 3, ATR smoothed with Wilder's RMA
  (ewm alpha=1/length), on hl2 basis. Produce a direction column: +1 uptrend,
  -1 downtrend.

**Entry**
- Long when Supertrend direction flips -1 -> +1 on the just-closed candle
- Short when it flips +1 -> -1
- Only one entry per flip candle per symbol (record the signal candle timestamp so a
  stop-out cannot re-enter on the same signal)
- One open position per symbol at a time
- No new entries inside the Friday close window

**Stop loss**
- Long: lowest low of the last 10 closed candles
- Short: highest high of the last 10 closed candles

**Position sizing**
- Risk a fixed {50} USD per trade. Convert (entry - stop) distance into lots using
  the symbol's tick size, tick value, contract size, volume step, and min/max volume
  from MT5 symbol_info. Round DOWN to the volume step. Skip the trade if the
  resulting size is 0 or the risk would exceed the budget.

**Trade management**
1. When price reaches 1R in profit (entry +/- the initial stop distance):
   close half the position, then move the stop to breakeven.
   - If the position is too small to halve (min lot), skip the partial and just move
     the stop to breakeven.
   - Mark the ticket as "partial taken" BEFORE the stop move, so a failed stop
     modification can never cause a second partial close.
   - If the breakeven stop modification fails (broker stops level, requote), retry it
     on a throttle until it succeeds.
2. The remaining half runs until Supertrend direction is against the position — exit
   on the *state* being opposite, not only on the exact flip candle, so a missed
   candle from a disconnect still exits.
3. Friday flatten: close every bot position at {21}:00 broker server time and block
   new entries after that. Read the broker clock from a tick; fall back to a UTC hour
   if unavailable.

**Ownership & state**
- Stamp every order with magic number {10}. Identify our positions by magic number,
  never by comment — brokers rewrite comments.
- Phase detection (has the partial been taken?) must survive a restart: treat a
  position as post-partial if the comment says so, OR the ticket is in the in-memory
  set, OR the stop already sits at breakeven.

**Runtime loop**
- Poll every 1 second, forever.
- Reconnect guard: if terminal_info() is missing or disconnected, shutdown,
  re-initialize, alert, and continue.
- Stale feed guard: if the newest candle timestamp has not advanced for
  {180} seconds, skip that symbol rather than trading on frozen data.
- Wrap each symbol's processing in try/except so one bad symbol can't kill the loop.
- Log to file and send Telegram alerts on: entry, partial + breakeven, reversal exit,
  Friday flatten, order failures, disconnects.

## Phases

**Phase 1 — Specification review.** Restate the strategy back to me as a precise
spec. List every ambiguity you found and the assumption you'd make for each. List the
failure modes you intend to defend against. Give me the module layout you propose.
Wait for my approval.

**Phase 2 — Vectorized backtest.** Build a standalone backtester over MT5 (or CSV)
M15 history for all five pairs. It must model the half-close and breakeven stop
honestly, including intrabar stop hits, spread, and per-symbol pip value. Output:
equity curve, CAGR, max drawdown, win rate, profit factor, average R, trade count,
per-symbol breakdown, and a trade log CSV. Show me the numbers and tell me honestly
whether the edge looks real or looks like noise.

**Phase 3 — Parameter sensitivity.** Sweep Supertrend length and multiplier, the
lookback for the stop, and the partial-take multiple. Show a heatmap or table. Tell
me whether the chosen values sit on a plateau or a spike — I care more about
robustness than the best backtest number.

**Phase 4 — Live bot.** Implement the real MT5 script. Requirements:
- Config at the top (symbols, risk, magic, paths, Telegram, Friday hour) or a
  config file — no magic numbers buried in logic.
- Every MT5 call checked for None and for retcode != TRADE_RETCODE_DONE, with
  retries where retrying is safe and idempotent.
- Correct filling mode negotiation per symbol.
- Price retrieval with retries.
- Structured logging to file plus console heartbeat.

**Phase 5 — Tests.** Unit tests with a faked MT5 module for: Supertrend correctness
against a known series, lot sizing across all five symbols including JPY pairs,
one-entry-per-flip guard, partial-then-breakeven ordering, reversal exit when the
flip candle was missed, Friday window logic across broker timezones, and the stale
feed guard.

**Phase 6 — Paper run checklist.** Give me a written runbook: how to run it on demo,
what to watch in the first week, which log lines mean trouble, and the specific
conditions under which I should shut it off.

## Rules for you
- Ask before adding indicators, filters, or "improvements" I didn't specify.
- If you think part of this strategy is unsound, say so in two sentences and then
  build it as specified anyway — the call is mine.
- Never invent backtest results. If you can't get data, say so.
- Keep secrets (Telegram token, account IDs, license credentials) out of source —
  read them from environment variables or a gitignored config file.
