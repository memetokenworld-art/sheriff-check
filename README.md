# Sheriff Check: token scanner and MCP server for Robinhood Chain

**Know what's behind every token.** Sheriff Check scans any token on Robinhood Chain (chain ID 4663) before you or your agent trades it: sell test, taxes, hidden owner powers, launch snipers, liquidity lock, holder concentration, fake tokenized stocks and live Pons launches.

- Website: https://sheriffscan.xyz
- MCP server (Streamable HTTP): `https://api.sheriffscan.xyz/mcp`
- REST API + OpenAPI: `https://api.sheriffscan.xyz/openapi.json`
- llms.txt: `https://api.sheriffscan.xyz/llms.txt`
- X: [@SHERIFFOFN](https://x.com/SHERIFFOFN)

Sheriff shows risk signals. It never tells anyone what to buy, never holds funds and does not sell rankings.

## Connect your agent

```json
{ "mcpServers": { "sheriff": { "url": "https://api.sheriffscan.xyz/mcp" } } }
```

Works with Claude, Cursor, Cline, VS Code and any client that speaks MCP over HTTP.

## Free tools

| Tool | What it does |
|---|---|
| `scan_token` | Full risk report for one token: sell test, taxes, owner powers, snipers, liquidity lock, verdict |
| `scan_tokens` | Batch scan |
| `simulate_trade` | Simulates a buy and a sell before the agent trades |
| `find_official_asset` | Checks if a "stock token" is the official one or a copycat ticker |
| `list_pons` / `get_pons_token` / `get_pons_holders` | Live Pons launches, bonding-curve progress, creator wallet, holders and wallet-to-wallet transfers |
| `get_swap_quote` | Quote with the safety check attached |
| `verify_report`, `watch_status`, `get_pricing` | Report verification, watch status, pricing |

Paid tools (guard checks, deep RWA checks, wallet watch, transaction check, feed) are listed by `get_pricing`.

## Example

Ask your agent: *"Check 0x... on Robinhood Chain with Sheriff before I trade it."*

## Safety

Read-only by default. Sheriff never asks for private keys and never signs for you. Results are signals, not financial advice.
