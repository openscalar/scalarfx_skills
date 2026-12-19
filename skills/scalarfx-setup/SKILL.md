---
name: scalarfx-setup
description: Connect an AI agent to the scalarfx MCP server and get a working trading environment — health checks, first broker account bootstrap (zero-account state), broker slots, and error triage. Use when the agent needs to verify scalarfx connectivity, register the first MT5 broker account, or diagnose 401/404/422 tool errors.
---

# scalarfx setup

You are operating **scalarfx** — a multi-user MetaTrader 5 relay — through its
MCP server (`scalarfx_mcpd`). This skill covers connectivity, bootstrap, slots,
and error diagnosis. For the actual work, load the companion skills:
`scalarfx-market-data`, `scalarfx-trade-execution`,
`scalarfx-broker-management`, `scalarfx-market-analysis`,
`scalarfx-trade-journal`.

The companion skills are also served live by the MCP server itself:
`list_skills` returns the index (name + description) and `get_skill` fetches
one skill's `SKILL.md` — or a file inside it, e.g.
`scalarfx-market-analysis` + `references/indicators.md`. Use them when a
companion skill is not installed locally; no manual install needed.

## Preconditions

1. A `scalarfxd` core node is running — the public node lives at
   `https://scalarfx.xyz` (REST + WebSocket, no port).
2. `scalarfx_mcpd` is running and this agent's MCP client is configured for it
   (e.g. `https://mcp.scalarfx.xyz/mcp` with an
   `Authorization: Bearer <scalarfx api key>` header). The client's key
   identifies the user per call; you never see or handle it.
3. The scalarfx tools are listed in your tool inventory (`health`, `account`,
   `open_market`, …). If they are missing, the MCP connection is the problem,
   not scalarfx.

## Connectivity check

Always start a session with:

1. `health` → `{"status":"ok"}` means the core node is reachable.
2. `version` → scalarfx build plus the live trade-server build of every
   registered broker account (`build: 0` + `error` = that broker is
   unreachable; the rest still work).
3. `list_broker_accounts` → quota and slots in use.

## Bootstrap: first broker account

A freshly issued API key has **no broker account yet**. Tools split into two
groups in that state:

- **Work with zero accounts:** `health`, `version`, `list_broker_accounts`,
  `add_broker`, `edit_broker`, `delete_broker` (authenticate by API key alone).
- **Fail until one account exists:** everything else.
  - no `slot` pin → `401 invalid API key` (key valid, resolves to no broker)
  - with a pin → `404 no broker account at slot N`

Bootstrap flow:

1. `list_broker_accounts` — confirm the registry is empty (or see quota).
2. Ask the user for the broker **server name** (exactly as listed in their
   trading terminal), **account login**, and **password**. Use them only inside
   the `add_broker` call; never echo the password back in chat.
3. `add_broker { server, account, password }` — credentials are validated
   against the **live** broker before anything is stored. A wrong login comes
   back as a tool error (HTTP 422 with the broker's message) and **nothing is
   stored**; fix the credentials and retry.
4. `account` — verify balance/equity/currency on the new slot (default =
   lowest slot in use).

Prefer a **demo** account for anything experimental.

## Broker slots

One user can hold several broker accounts, each on a **slot**:

- Omit `slot` → server default (lowest slot in use).
- Pass `slot: 2` → that broker for this one call.
- Unknown slot → `404`; malformed slot value → `400`.
- Management tools (`add_broker` / `edit_broker` / `delete_broker`) take
  `slot` as the **registry** slot, not a trade pin.

Always state which slot a trading action targets when more than one account is
registered — ask the user if it is ambiguous.

## Error triage

Tool errors arrive as `scalarfx HTTP <status>: <server message>`.

| Status | Meaning | Action |
|---|---|---|
| 401 | invalid API key — or a valid key with no broker account on an unpinned call | run `list_broker_accounts`; bootstrap if empty |
| 400 | malformed slot value | fix the `slot` argument |
| 404 | unknown slot / missing symbol / no market-depth data for symbol | check slot with `list_broker_accounts`; check spelling with `list_symbols`; DOM absence is broker behavior, not a bug |
| 422 | broker refusal (retcode in the message) or credential-validation failure | read the retcode (below); do not blind-retry mutations |

A successful mutation returns a receipt with `retcode: 10009` (done). Broker
refusals inside 422 messages carry a retcode too:

| Retcode | Meaning |
|---|---|
| 10006 / 10013 | request rejected / invalid request |
| 10014 | invalid volume (check `volume_step` / `min_volume` in `symbol_spec`) |
| 10016 | invalid stops (respect `stops_level`) |
| 10017 | trade disabled on the account |
| 10018 | market closed (weekends — use 24/7 synthetic symbols for tests) |
| 10019 | not enough money (check `calc_margin` first) |
| 10020 | price changed (requote — re-fetch `quote`, confirm with user) |

## Safety rules

- Never place a destructive call (`close_all`, `cancel_order`, `delete_broker`)
  without explicit user confirmation in this conversation.
- Never invent credentials or slot numbers; read them from
  `list_broker_accounts`.
- Broker wire state can lag a few seconds after opens/closes — after any
  mutation, re-read (`list_positions` / `list_orders` / `account`) to verify
  instead of trusting the receipt alone.
