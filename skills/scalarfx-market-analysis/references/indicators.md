# Indicator formulas

Compute these from the `candles`/`chart` OHLCV arrays
(`time`, `open`, `high`, `low`, `close`, `volume` = tick_volume). Bars are
oldest-first unless the tool says otherwise; state the order you assumed.
All prices in symbol price units; `point` comes from `symbol_spec`.

## Simple moving average (SMA n)

```
SMA[i] = mean(close[i-n+1 .. i])
```

Valid from bar `n-1`. Trend filter: price above/below SMA200; alignment
SMA20 > SMA50 > SMA200 = bullish stack (reverse = bearish).

## Exponential moving average (EMA n)

```
k = 2 / (n + 1)
EMA[0] = close[0]                       // or SMA(n) seed; state which
EMA[i] = k * close[i] + (1 - k) * EMA[i-1]
```

EMA20/EMA50/EMA200 cross states are the standard trend read. Crossover of the
fast over the slow = momentum shift; count bars since the cross.

## RSI (14) — Wilder smoothing

```
gain[i] = max(close[i] - close[i-1], 0)
loss[i] = max(close[i-1] - close[i], 0)

avg_gain[0] = mean(gain[1..n])          // n = 14, simple seed
avg_loss[0] = mean(loss[1..n])
avg_gain[i] = (avg_gain[i-1] * (n-1) + gain[i]) / (n-1)
avg_loss[i] = (avg_loss[i-1] * (n-1) + loss[i]) / (n-1)

RSI = 100 - 100 / (1 + avg_gain / avg_loss)   // avg_loss = 0 → RSI = 100
```

Reads: >70 overbought, <30 oversold — in a strong trend these persist, so
prefer **divergence**: price new high but RSI lower high = bearish
divergence; price new low but RSI higher low = bullish divergence.

## MACD (12, 26, 9)

```
MACD line  = EMA12 - EMA26
Signal     = EMA9 of the MACD line
Histogram  = MACD - Signal
```

Reads: line crossing above signal = bullish momentum shift; histogram
shrinking = momentum fading before the cross. Zero-line cross = trend regime
change.

## ATR (14) — Wilder

```
TR[i] = max(
  high[i] - low[i],
  |high[i] - close[i-1]|,
  |low[i]  - close[i-1]|
)
ATR[i] = Wilder-smoothed TR (same recursion as RSI averages)
```

Reads: absolute volatility in price units. Use for:
- stop distance (e.g. 1.5–2 × ATR beyond structure),
- regime: ATR rising = expanding volatility (breakouts more reliable),
  ATR falling = squeeze (watch for breakout).

## Bollinger bands (20, 2)

```
mid   = SMA20
dev   = 2 × stdev(close[i-19 .. i])      // population std dev
upper = mid + dev
lower = mid - dev
bandwidth = (upper - lower) / mid
```

Reads: bandwidth at lows = squeeze (direction unknown — wait for the break);
price walking the upper/lower band = strong trend, not overbought per se.

## Volume / tick flow

`volume` on scalarfx candles is **tick volume**, not traded volume — treat it
as activity, not size. Rising tick volume on a breakout = participation;
breakout on falling tick volume = suspect.

## Support / resistance zones

1. Collect swing highs/lows: bar `i` is a swing high if
   `high[i] > high[i±1..k]` (k = 2–5 bars each side; state k).
2. Cluster swings within ~1 × ATR → zone (price level + reaction count).
3. A zone reacted to ≥2 times and was not broken = valid; broken zones flip
   polarity (resistance → support).

## Rounding & sanity

- Round displayed prices to the symbol's `digits` (from `symbol_spec`).
- Indicator seeds need `n` bars minimum — with `count: 200` every indicator
  above is valid; with fewer bars, say which are unreliable.
- Never present an indicator value without its period (RSI(14), not "RSI").
