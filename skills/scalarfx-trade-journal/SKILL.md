---
name: scalarfx-trade-journal
description: Review trading performance from scalarfx MCP — realized P&L, win rate, per-symbol and per-day breakdowns from deal history, pending-order outcomes, and deposits/withdrawals kept apart from trading results. Use when the user asks how their trading is doing, wants a post-mortem of closed trades, or an audit of a UTC window.
---

# scalarfx trade journal

Review what actually happened — read-only. Every number must trace back to a
`list_deals` / `list_history_orders` / `account` call in this conversation;
never reconstruct history from memory or from a previous session.

## Ground rules

1. **Read-only.** This skill never places, modifies, or closes anything —
   trading stays in `scalarfx-trade-execution`.
2. **State the scope.** Window (UTC epoch seconds), broker `slot`, and account
   currency (from `account`) go into the report.
3. **Separate the money.** Deposits, withdrawals, and balance adjustments are
   not trades — report them apart from trading results, never blended in.
4. **No advice.** Report what happened and where the leaks are; the user
   decides what to change.

## Workflow

### 1. Scope

- Window: `from`/`to` UTC epoch seconds (from inclusive, to exclusive).
  `list_deals` has no pagination — for long spans pull monthly chunks and
  stitch.
- Broker: pin `slot` per account when several are registered (omit = server
  default, lowest slot in use).
- Context: `account` for currency, balance, equity.

### 2. Fetch

| Need | Tool | Parameters |
|---|---|---|
| Executed deals | `list_deals` | `from`, `to`, `slot?` |
| Pending-order history | `list_history_orders` | `from`, `to`, `slot?` |
| Account context | `account` | `slot?` |
| Still-open positions | `list_positions` | `symbol?`, `group?`, `ticket?`, `slot?` |

### 3. Classify deals

Each `DealDto`: `ticket` is the **deal** id — the position ticket is in
`position`. Fields that matter: `kind`, `entry`, `symbol`, `volume`, `price`,
`profit`, `commission`, `swap`, `time` (UTC epoch seconds).

Standard MT5 codes (the relay passes them through raw):

- `kind`: 0 = buy, 1 = sell — trade executions; 2/3 = balance / credit
  operations (deposits, withdrawals, adjustments) — **not trades**.
- `entry`: 0 = position opened, 1 = closed, 2 = closed by the opposite
  position, 3 = opened and closed in a single deal.

Broker sign conventions for `commission` and `swap` vary — sum the three
components (`profit`, `commission`, `swap`) and report each separately; do not
silently blend them into one number.

### 4. Reconstruct positions

Group deals by `position` ticket: opens vs closes → one realized result per
closed position. Positions still open at `to` (or visible in `list_positions`
now) are **unrealized** — exclude them from realized stats or mark them
clearly as open.

### 5. Metrics

- Win rate: closed positions with a positive realized result / all closed.
- Average win, average loss, profit factor (gross wins / gross losses).
- Best trade, worst trade.
- Breakdowns: by symbol, by day (UTC), by direction (buy/sell) when useful.
- Pending orders: `list_history_orders` alone carries no fill-state flag —
  cross-reference its tickets against the deals to see which actually filled.

### 6. Output format

```text
Window / slot / currency
Realized P&L:   total — components shown (profit, commission, swap)
Win rate:       X of Y closed positions
Avg win / loss: ...    Profit factor: ...
Best / worst:   trade + result
By symbol:      ...
By day:         ...
Balance ops:    deposits / withdrawals in the window (apart from trading)
Open now:       unrealized positions from list_positions — flagged, not counted
```

## Honesty checklist

- Is every number traceable to a tool call in this conversation? ✓
- Are deposits/withdrawals separated from trading results? ✓
- Are profit / commission / swap shown as components, not blended? ✓
- Are window, slot, and currency stated? ✓
- Is the report free of advice or promised outcomes? ✓