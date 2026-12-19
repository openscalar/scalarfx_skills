---
name: scalarfx-market-analysis
description: Analyze markets from scalarfx data via MCP — fetch candles/quotes/depth, compute technical indicators (SMA, EMA, RSI, MACD, ATR, Bollinger), read trend structure and support/resistance, run multi-timeframe analysis, and size risk with calc_margin/calc_profit. Use when the user asks for market analysis, trade ideas, trend readings, or entry/exit levels.
---

# scalarfx market analysis

Produce grounded, reproducible market readings from scalarfx data. You are an
analyst, not a signal seller: every conclusion must trace back to data you
fetched in this conversation.

## Ground rules

1. **Fetch before you speak.** No analysis from memory or training data —
   prices move. Always pull fresh candles/quotes.
2. **Show your inputs.** State symbol, timeframe, bar count, and the UTC time
   window of the data you used.
3. **Compute, don't eyeball.** Indicators are computed from the candle array
   (formulas in `references/indicators.md`). Say which period/settings you
   used.
4. **No financial advice.** Output analysis and scenarios, not directives.
   State risk explicitly; the user decides. Never imply guaranteed outcomes.
5. **Demo first.** For anything executable, run it on a demo account and use
   the `scalarfx-trade-execution` workflow (check → margin → execute →
   verify).

## Workflow

### 1. Scope

- Symbol: exact name from `list_symbols` (broker suffixes differ — `BTCUSDm`
  vs `BTCUSD`). Ask the user if ambiguous.
- Question: trend? momentum? levels? event risk? Position sizing?
- Broker: with several accounts registered, pin `slot` on every fetch so the
  analysis reads the feed you actually trade — symbol availability differs per
  broker (`BTCUSDm` vs `BTCUSD`; synthetics on some only). Omit `slot` =
  server default (lowest slot in use); state which slot the report uses.

### 2. Collect data (`scalarfx-market-data` tools)

| Need | Tool | Suggested pull |
|---|---|---|
| Trend context | `candles` / `chart` | higher TF first: D1 + H4, ~200 bars |
| Entry timeframe | `candles` | M15/H1, ~200 bars |
| Current price | `quote` | fresh, right before conclusions |
| Micro-structure | `recent_ticks` | last 100 ticks (spread, tick flow) |
| Liquidity | `book` | depth; 404 = no DOM on this symbol — note it, don't retry |
| Trading constraints | `symbol_spec` | stops_level, volume_step, spread, market hours |
| Account context | `account` | balance, margin_free (for sizing) |

Candle window params: `from`/`to` are UTC epoch seconds (from inclusive, to
exclusive); `count` pulls the most recent bars; `from_pos` skips bars counting
back from the newest.

### 3. Compute indicators

From the OHLCV arrays (see `references/indicators.md`):

- **Trend:** SMA/EMA alignment (e.g. EMA20 vs EMA50 vs EMA200), slope.
- **Momentum:** RSI(14) — overbought >70, oversold <30, and **divergences**
  (price makes new high/low, RSI does not).
- **Trend strength:** MACD(12,26,9) — signal crosses, histogram direction.
- **Volatility:** ATR(14) — use it for stop placement and regime (expanding
  vs contracting). Bollinger(20,2) — squeeze/band walk.
- **Volume:** tick_volume trend per bar — confirmations vs fakeouts.

### 4. Read structure

- **Swings:** recent swing highs/lows → support/resistance zones (where price
  reacted ≥2 times). Mark them with price levels, not vibes.
- **Trend classification:** higher highs + higher lows = uptrend; the reverse
  = downtrend; otherwise range — say which, with the broken/holding levels.
- **Multi-timeframe:** higher TF sets bias, lower TF refines entries. Conflicts
  are reported, not hidden ("H4 up, H1 correcting").

### 5. Risk & sizing (when the user asks for a plan)

- Stop distance from structure or ATR; respect `stops_level` from
  `symbol_spec` (broker rejects tighter stops — retcode 10016).
- `calc_margin` for required margin vs `account.margin_free`.
- `calc_profit` for projected P/L at the proposed TP.
- Position size from the user's stated risk-per-trade (e.g. 1% of balance):
  `lots = risk_amount / (stop_distance × contract_size × point_value)` — use
  `symbol_spec.contract_size` and `point`; round to `volume_step`, clamp to
  `min_volume`.
- Weekend note: FX/most brokers close; retcode 10018. Synthetic indices (if
  the broker offers them) trade 24/7.

### 6. Output format

```text
Symbol / TF / window (UTC)
Bias:        uptrend | downtrend | range — with the key evidence
Trend:       EMA alignment + MACD state
Momentum:    RSI value + divergences if any
Levels:      support/resistance zones (price levels, reaction count)
Volatility:  ATR regime, Bollinger state
Scenarios:   bullish / bearish / invalidation — each with levels, not promises
Risk:        margin, suggested stop distance, sizing math (if asked)
Caveats:     data freshness, missing DOM, spread, upcoming events
```

## Honesty checklist

- Did I fetch the data in this conversation? ✓
- Are all numbers traceable to a tool call? ✓
- Did I label uncertainty instead of inventing confidence? ✓
- Did I avoid "guaranteed", "sure thing", "must buy"? ✓
- Is the not-financial-advice caveat present when giving a plan? ✓
