---
name: scalarfx-market-data
description: Read market data and account state from scalarfx via MCP — symbols and specs, quotes, ticks, market depth (DOM), candles, charts, deals, order history, positions and pending orders. Use whenever the agent needs prices, symbol specifications, historical candles, or current book state before analysis or trading.
---

# scalarfx market data

Read-only tools. Every one takes an optional `slot` pin (omit = server default,
lowest slot in use); state the slot when several broker accounts are registered.

All timestamps are **UTC**: epoch seconds (`time`) or epoch milliseconds
(`time_ms`).

## Tools & parameters

| Tool | Parameters | Returns |
|---|---|---|
| `account` | `slot?` | balance, equity, margin, margin_free, margin_level, currency, leverage, `is_demo`, `trade_allowed`, server build |
| `list_symbols` | `slot?` | every tradable symbol: name, description, digits, point, contract_size, min_volume, volume_step, stops_level, spread, trade_mode, execution_mode, market hours |
| `symbol_spec` | `name` (exact), `slot?` | spec of one symbol |
| `quote` | `symbol`, `slot?` | latest tick: bid, ask, last, tick_volume, time_ms |
| `recent_ticks` | `symbol`, `count?` (default 100), `slot?` | recent tick history |
| `book` | `symbol`, `slot?` | market depth: bids/asks, best first (price + volume per level) |
| `candles` | `symbol`, `tf?`, `count?`, `from?`, `to?`, `from_pos?`, `slot?` | OHLCV bars |
| `chart` | `symbol`, `tf`, `range`, `count?`, `slot?` | OHLCV bars for a named range |
| `list_positions` | `symbol?`, `group?`, `ticket?`, `slot?` | open positions |
| `list_orders` | `symbol?`, `group?`, `ticket?`, `slot?` | pending orders |
| `list_deals` | `from`, `to` (epoch seconds, from inclusive, to exclusive), `slot?` | filled deals |
| `list_history_orders` | `from`, `to` (epoch seconds), `slot?` | historical orders |

## `tf` values

`M1`, `M5`, `M15`, `M30`, `H1`, `H4`, `D1`. Omitted on `candles` = server
default; required on `chart`.

## `chart` ranges

- `"current"` — the most recent `count` bars.
- `"2026-12-17"` — bars for one calendar day (UTC).
- `"2026-12-14..2026-12-17"` — inclusive date range.

## Symbol naming quirks

- Symbol names are **broker-specific**: some brokers suffix symbols
  (`BTCUSDm` vs `BTCUSD`). Never guess — run `list_symbols` first and use the
  exact name.
- `symbol_spec` is the source of truth for trading constraints:
  `min_volume`, `volume_step`, `stops_level` (minimum SL/TP distance in price),
  `trade_mode` (full / long-only / short-only / close), `execution_mode`
  (filling policies the broker accepts), `spread`, market open hours.

## Market depth (`book`)

Some brokers/symbols have **no DOM** — the tool returns a 404 with a clear
message. That is broker behavior, not a failure: fall back to `quote` +
`recent_ticks` and say so. Never retry a missing-DOM 404 in a loop.

## Freshness

Quotes and candles come from the broker wire and can lag a few seconds. For
analysis this is fine; for execution decisions re-fetch `quote` immediately
before acting, and after any mutation re-read state (positions/orders/account)
to verify — receipts can arrive before the wire snapshot settles.

## Typical reads

```text
What can I trade?            list_symbols → pick exact name → symbol_spec
Where is price now?          quote (and recent_ticks for micro-structure)
How thick is the book?       book (404 → no DOM, use quote)
History for analysis?        candles / chart (see scalarfx-market-analysis)
What am I holding?           list_positions + list_orders (+ account)
What happened before?        list_deals / list_history_orders in a UTC window
```
