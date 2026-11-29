# Changelog

Notable changes to the OpenFinance MCP server documentation. The server itself is hosted at `https://api.openfinance.tech/agent/mcp`; nothing in this repo runs. Dates are UTC.

## 1.0.1 (2026-11-30)

Documents server changes live since 29 Nov 2026.

- `relay_execute` and `onchain_jupiter_execute` run a quote the user approved, and only if the fresh price still pays at least the approved minimum.
- `polymarket` has 33 actions: new `withdraw_status`. Withdrawals have a bridge minimum ($2 on most chains), checked before anything moves.
- Hyperliquid funding: move USDC in through Relay to chain `1337` (Perps USDC) with the recipient left empty. The Hyperliquid address is the user's own wallet, not a bridge. `usePermit` moves USDC without gas from EVM chains.

## 1.0.0 (2026-11-25)

- First tagged release: README with install guides for each client, tool reference (18 tools), registry manifest (`tech.openfinance/trading`), AGENTS.md, SECURITY.md, MIT licence.
