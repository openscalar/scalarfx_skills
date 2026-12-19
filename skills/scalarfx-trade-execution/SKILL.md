---
name: scalarfx-trade-execution
description: Execute and manage MT5 trades through scalarfx MCP — pre-flight checks (check_order, calc_margin, calc_profit), market and pending order execution, modify/cancel, partial and full closes, and the emergency close_all sweep. Use for any order placement, position management, or exit; includes retcode handling and safety rules for destructive calls.
---

# scalarfx trade execution

Destructive surface. Rules first, tools second.

## Safety rules (non-negotiable)

1. **Confirm before every destructive call** (`open_market`, `place_pending`,
   `modify_*`, `cancel_order`, `close_position`, `close_all`) unless the user
   already gave an explicit instruction covering this exact action. Show
   symbol, side, volume, prices, and slot; wait for the go-ahead.
2. **Never blind-retry a mutation.** A 422/timeout may mean the broker already
   executed it. Re-read state (`list_positions` / `list_orders` /
   `list_deals`) before deciding anything.
3. **Verify after every fill.** Wire snapshots lag seconds: after a receipt,
   re-read positions/orders and confirm the ticket, SL/TP, and volume actually
   landed.
4. `close_all` is an **emergency sweep only** — it closes every position on
   the resolved slot. Never call it as cleanup; close specific tickets.
5. State the **slot** every time when more than one broker account is
   registered; the default is the lowest slot in use, which may not be what
   the user means.

## Standard workflow

```text
1. symbol_spec   → volume_step, min_volume, stops_level, execution_mode
2. quote         → current bid/ask (fresh — re-fetch right before execution)
3. check_order   → would the broker accept this? (retcode 0 = yes)
4. calc_margin   → margin required; compare with account.margin_free
5. calc_profit   → projected P/L at target SL/TP prices
6. execute       → open_market / place_pending
7. verify        → list_positions / list_orders (poll, wire lags seconds)
8. manage/exit   → modify_position / close_position / cancel_order
```

## Pre-flight tools

### `check_order`

Mirrors the broker's own validation — nothing is executed. Parameters:

| Param | Notes |
|---|---|
| `action` | 3 = market, 5 = pending, 6 = modify position, 7 = modify order, 8 = cancel |
| `order_type` | 0 = buy, 1 = sell |
| `symbol`, `volume`, `price`, `sl`, `tp` | as for the real order (`sl`/`tp`: 0 = none) |
| `stoplimit` | stop-limit order price (for stop-limit types) |
| `type_filling` | 0 = FOK, 2 = return (match the symbol's `execution_mode`) |
| `type_time` / `expiration` | 0 = GTC; expiration = epoch seconds (0 = none) |
| `position` / `order` / `position_by` | tickets for modify/cancel checks |
| `deviation` | slippage in points |
| `comment`, `slot?` | |

Response echoes the normalized request plus projected balance/equity/margin;
`retcode: 0` means it would be accepted.

### `calc_margin` / `calc_profit`

- `calc_margin { action: 3, symbol, volume, price }` → margin required.
- `calc_profit { action: 3, symbol, volume, price_open, price_close }` →
  projected profit/loss.

Use both for position sizing: risk per trade = distance to SL × contract size;
compare against `account` balance and a user-stated risk percent.

## Execution tools

### `open_market`

`{ symbol, side: "buy"|"sell", volume, sl?, tp?, comment?, slot? }`
— `sl`/`tp`: 0 = none. Receipt: `TradeReceiptDto { retcode, ticket?, deal?, price? }`.

### `place_pending`

`{ symbol, kind, volume, price, sl?, tp?, stoplimit?, comment?, slot? }`

| `kind` | Trigger semantics |
|---|---|
| `buy_limit` / `sell_limit` | below / above market |
| `buy_stop` / `sell_stop` | above / below market |
| `buy_stop_limit` / `sell_stop_limit` | `price` = trigger, `stoplimit` = limit order price |

### Receipts

`retcode: 10009` = done. Anything else is a broker refusal — read it (see
`scalarfx-setup` retcode table) and report to the user; do not auto-retry.

## Management tools

| Tool | Parameters | Notes |
|---|---|---|
| `modify_position` | `ticket`, `sl`, `tp` (both required; 0 = none) | both fields are always sent |
| `modify_order` | `ticket`, `price`, `sl?`, `tp?` | pending trigger price |
| `cancel_order` | `ticket` | removes the pending order |
| `close_position` | `ticket`, `volume?` | omit `volume` = whole position; `Some(v)` = partial close |
| `close_all` | `slot?` | **emergency**: closes every position on the slot; multi-pass, best effort; returns `{ closed: [...receipts], failed: [...per-ticket errors] }` |

Tickets: positions and orders have their own ticket spaces — read them from
`list_positions` / `list_orders`. In deal history (`list_deals`), the deal id
is `ticket`; the related position/order tickets live in the `order` /
`position` fields.

## Error handling

- **422 + retcode** → broker refusal. Map: 10014 invalid volume → re-check
  `volume_step`; 10016 invalid stops → respect `stops_level`; 10018 market
  closed → weekend, suggest 24/7 synthetics for tests; 10019 not enough money
  → reduce volume or free margin; 10020 price changed → re-quote and confirm.
- **Timeout/transport error after a mutation** → the order may have executed:
  poll `list_positions` / `list_orders` / `list_deals` before any retry.
- After closing, poll until the position is actually gone (wire lag).
