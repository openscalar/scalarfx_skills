# scalarfx_skills

Agent Skills for operating **scalarfx** — the multi-user MetaTrader 5 core-node
relay — through its MCP server. Each skill is a `SKILL.md` document an AI agent
loads when the task matches: it teaches the agent the exact `scalarfx_mcpd`
tools, the safe workflows around them, and how to turn raw market data into
grounded analysis.

```
AI agent ── loads skill ──▶ calls scalarfx MCP tools ──▶ scalarfx_mcpd ──▶ scalarfxd ──▶ MT5 brokers
```

## Skills

| Skill | What it teaches |
|---|---|
| [`scalarfx-setup`](skills/scalarfx-setup/SKILL.md) | Connectivity, first broker account bootstrap (zero-account state), broker slots, 401/404/422 error triage |
| [`scalarfx-market-data`](skills/scalarfx-market-data/SKILL.md) | Reading symbols/specs, quotes, ticks, DOM, candles, charts, deals, history, positions, orders |
| [`scalarfx-trade-execution`](skills/scalarfx-trade-execution/SKILL.md) | Pre-flight checks → execution → verification → management, retcode handling, destructive-call safety |
| [`scalarfx-broker-management`](skills/scalarfx-broker-management/SKILL.md) | Registry: list/add/edit/delete broker accounts, live credential validation, quota |
| [`scalarfx-market-analysis`](skills/scalarfx-market-analysis/SKILL.md) | Indicator computation (SMA/EMA/RSI/MACD/ATR/Bollinger), trend & S/R structure, multi-timeframe workflow, risk sizing |
| [`scalarfx-trade-journal`](skills/scalarfx-trade-journal/SKILL.md) | Performance review: realized P&L, win rate, per-symbol/per-day breakdowns from deal history, deposits kept apart from trades |

The analysis skill ships a formulas reference:
[`references/indicators.md`](skills/scalarfx-market-analysis/references/indicators.md).

Together they cover the full 30-tool MCP surface:
`health`, `version`, `account`, `list_symbols`, `symbol_spec`, `quote`,
`recent_ticks`, `book`, `candles`, `chart`, `list_deals`,
`list_history_orders`, `list_positions`, `list_orders`,
`list_broker_accounts`, `check_order`, `calc_profit`, `calc_margin`,
`open_market`, `place_pending`, `modify_position`, `modify_order`,
`cancel_order`, `close_position`, `close_all`, `add_broker`, `edit_broker`,
`delete_broker`, plus `list_skills` / `get_skill` — the MCP server also
serves these skill documents live (no install needed; see
[scalarfx_mcp](https://github.com/openscalar/scalarfx_mcp)).

## Requirements

1. A running **scalarfx** stack: `scalarfxd` core node + `scalarfx_mcpd`
   (see [scalarfx_mcp](https://github.com/openscalar/scalarfx_mcp)).
2. An MCP client configured for the server — e.g. an OpenCode-style remote
   config:

   ```json
   {
     "mcp": {
       "scalarfx": {
         "type": "remote",
         "url": "https://mcp.scalarfx.xyz/mcp",
         "enabled": true,
         "headers": {
           "Authorization": "Bearer scalarfx_..."
         }
       }
     }
   }
   ```

   `headers.Authorization` carries the user's scalarfx API key and overrides
   the server's env-bound key per call (use **https** beyond localhost — the
   key travels in the header). Skills never handle the key themselves.
3. An agent runtime that supports the Agent Skills format
   (`SKILL.md` with YAML frontmatter).

## Installation

Copy the skill directories into your agent's skills folder:

| Runtime | Location |
|---|---|
| Claude Code | `~/.claude/skills/scalarfx-*/` |
| OpenCode | `~/.config/opencode/skill/scalarfx-*/` |
| Other Agent Skills runtimes | the runtime's skills directory |

```sh
git clone https://github.com/openscalar/scalarfx_skills
cp -r scalarfx_skills/skills/scalarfx-* ~/.claude/skills/
```

Skills are auto-discovered by name/description — no registration step. Ask
your agent something like *"check my scalarfx account"* or *"analyze BTCUSD on
H4"* and the matching skill loads.

## Design notes

- **Skills are documentation, not code.** They contain no credentials, no
  server state — only tool semantics, workflows, and safety rules. Everything
  executes through the agent's existing MCP connection.
- **Safety by default:** destructive calls require explicit user confirmation,
  mutations are never blind-retried, post-fill state is always re-verified
  (broker wire lags seconds), and analysis output carries a not-financial-advice
  caveat.
- **Grounded analysis:** every market conclusion must trace to data fetched in
  the same conversation — no analysis from memory.

## Repository layout

```
scalarfx_skills/
├── README.md
├── LICENSE
└── skills/
    ├── scalarfx-setup/SKILL.md
    ├── scalarfx-market-data/SKILL.md
    ├── scalarfx-trade-execution/SKILL.md
    ├── scalarfx-broker-management/SKILL.md
    ├── scalarfx-market-analysis/
    │   ├── SKILL.md
    │   └── references/indicators.md
    └── scalarfx-trade-journal/SKILL.md
```

## License

[MIT](LICENSE)
