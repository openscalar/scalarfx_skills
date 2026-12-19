---
name: scalarfx-broker-management
description: Manage the user's MT5 broker account registry through scalarfx MCP — list broker accounts and quotas, register a new account with live credential validation, edit credentials, and delete accounts. Use when the agent needs to add, change, or remove broker accounts, check slot usage/quota, or troubleshoot credential errors.
---

# scalarfx broker management

These tools act on the user's **registry** (which broker accounts exist and on
which slots), not on trade execution. They work even with **zero** broker
accounts registered — a fresh API key can register its first account through
them.

## Tools

### `list_broker_accounts`

Returns `broker_account_amount` (quota), `max_slots`, `used`, and the account
list: each entry is `slot`, `account` (login), `server`. **Passwords are never
returned** in any response.

### `add_broker`

`{ server, account, password }`

- `server`: trade server name **exactly as listed in the user's trading
  terminal** (e.g. the broker's demo server string) — not a brand nickname.
- `account`: MT5 login number.
- `password`: validated against the **live** broker before anything is stored.

Behavior:

- Registers on the next free slot within quota.
- Invalid credentials → tool error **HTTP 422** carrying the broker's message;
  **nothing is stored** — fix and retry.
- Quota exhausted → error; delete an account or raise the quota (server-side
  CLI operation) first.

### `edit_broker`

`{ slot, server?, account?, password? }` — registry **slot** of the account to
edit. Omitted fields stay unchanged; the merged result is validated live
before storage. Changing the password alone is the common case (broker
forced a reset).

### `delete_broker`

`{ slot }` — registry slot to remove. Destructive: positions/orders on that
broker become unreachable (they are not deleted broker-side). Confirm with the
user first; if the account has open positions, say so and suggest closing them
first (via `scalarfx-trade-execution` on that slot).

## Registry slot vs trade slot

- Management tools: `slot` = **registry slot** (which account row to act on).
- Trading/read tools: `slot` = pin selecting which broker to act against.
- Same numbering; different meaning. When in doubt, read
  `list_broker_accounts` first.

## Security rules

- Never echo a password back in chat after using it — not in a summary, not
  in an error report.
- Never store credentials in files, notes, or memory; they exist only inside
  the `add_broker` / `edit_broker` call.
- Prefer demo accounts for experiments; a real-money account needs explicit
  user confirmation each time it is registered.

## Typical flows

```text
First account:      list_broker_accounts → add_broker → account (verify)
Rotate password:    edit_broker { slot, password } (merged creds validated live)
Swap broker:        add_broker (new slot) → verify → delete_broker (old slot)
Quota check:        list_broker_accounts → used vs broker_account_amount
```
