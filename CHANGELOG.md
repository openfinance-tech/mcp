# Changelog

Notable changes to the OpenFinance MCP server documentation. The server itself is hosted at `https://api.openfinance.tech/agent/mcp`; nothing in this repo runs. Dates are UTC.

## 1.0.3 (2026-12-28)

Documents server changes live since 18 Dec 2026.

- New `web_search` and `web_fetch` tools (21 tools in all), paid from credits: at most 0.14 credits a search and 0.02 a page. Limits for each user: 2 at once, 20 a minute, 300 a day. New errors: `402 WEB_CREDITS_EXHAUSTED`, `429 WEB_LIMITED`, `503 WEB_UNAVAILABLE`.
- Hyperliquid: `get_open_orders` always answers a plain list. `place_order` and `cancel_order` take at most 100 items in one call.
- Polymarket: ask `get_events` for 5 or fewer at a time; a tool answer over 4 MB is refused. `get_orderbooks` answers one book for one token and a list for several.
- Troubleshooting: `redeem_all` failing on older multi-outcome markets (known issue, redeem one market at a time), and `withdraw_status` answering `BRIDGE_REFUSED` when the bridge can't answer, most often for an address it doesn't know.
- If a client lists 19 tools, the web tools aren't switched on for that account.

## 1.0.2 (2026-12-18)

Documents server changes live since 30 Nov 2026.

- New `get_credits` tool (19 tools in all): the user's credits and today's free data lookups. Free to call.
- The `onchain_*` data tools (search, price, metadata, holdings) use one lookup per call from the free daily data (resets 00:00 UTC), then credits. A batch of up to 25 tokens is one lookup. When both run out they answer `402 DATA_CREDITS_EXHAUSTED` and nothing is charged.
- `onchain_get_address_holdings` returns the native coin and every token on one chain, each with its USD price. It no longer returns NFTs.
- API keys are shown only once, when they're made. A key can be **Read only**: writes are refused with `403 read_only_key`.
- OAuth consent asks for an authenticator code when the account has one.
- Polymarket: new markets pay winnings in pUSD; older ones still pay USDC.e (`wrap_collateral` converts it).
- Troubleshooting: `402 DATA_CREDITS_EXHAUSTED`, `403 read_only_key` and `503 HYPERLIQUID_BUSY`.

## 1.0.1 (2026-11-30)

Documents server changes live since 29 Nov 2026.

- `relay_execute` and `onchain_jupiter_execute` run a quote the user approved, and only if the fresh price still pays at least the approved minimum.
- `polymarket` has 33 actions: new `withdraw_status`. Withdrawals have a bridge minimum ($2 on most chains), checked before anything moves.
- Hyperliquid funding: move USDC in through Relay to chain `1337` (Perps USDC) with the recipient left empty. The Hyperliquid address is the user's own wallet, not a bridge. `usePermit` moves USDC without gas from EVM chains.

## 1.0.0 (2026-11-25)

- First tagged release: README with install guides for each client, tool reference (18 tools), registry manifest (`tech.openfinance/trading`), AGENTS.md, SECURITY.md, MIT licence.
