<p align="center">
  <a href="https://openfinance.tech/agents">
    <img src="./assets/banner.png" alt="OpenFinance: the trading MCP server for AI agents. Crypto, perps, stocks, prediction markets, forex and memecoins." width="100%" />
  </a>
</p>

<h1 align="center">OpenFinance MCP Server</h1>

<p align="center">
  <b>A trading MCP server for AI agents.</b><br />
  Research and trade crypto, stocks, prediction markets, forex and memecoins through one remote MCP connection. Nothing to install.
</p>

<p align="center">
  <a href="#quick-start"><img alt="MCP: Streamable HTTP" src="https://img.shields.io/badge/MCP-Streamable_HTTP-111111?style=flat-square" /></a>
  <a href="#authentication"><img alt="Auth: OAuth or API key" src="https://img.shields.io/badge/Auth-OAuth_%7C_API_key-111111?style=flat-square" /></a>
  <a href="#tool-reference"><img alt="21 tools, 100+ actions" src="https://img.shields.io/badge/Tools-21_tools_%C2%B7_100%2B_actions-111111?style=flat-square" /></a>
  <a href="https://docs.openfinance.tech"><img alt="Docs" src="https://img.shields.io/badge/Docs-docs.openfinance.tech-2563eb?style=flat-square" /></a>
  <a href="https://x.com/openfinancelabs"><img alt="Follow on X" src="https://img.shields.io/badge/X-@openfinancelabs-000000?style=flat-square&logo=x" /></a>
</p>

<p align="center">
  <a href="https://glama.ai/mcp/connectors/tech.openfinance/trading"><img alt="Glama score for the OpenFinance MCP connector" src="https://glama.ai/mcp/connectors/tech.openfinance/trading/badges/score.svg" /></a>
  <a href="https://github.com/punkpeye/awesome-remote-mcp-servers"><img alt="Listed in Awesome Remote MCP Servers" src="https://awesome.re/mentioned-badge.svg" /></a>
  <a href="https://www.tensorblock.co/mcp/servers/github-openfinance-tech-mcp-fbd48f53"><img src="https://mcp-index.tensorblock.co/v1/servers/github-openfinance-tech-mcp-fbd48f53/badge.svg" alt="Indexed on TensorBlock MCP Index" /></a>
</p>

<p align="center">
  <a href="https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=OpenFinance&connectorUrl=https%3A%2F%2Fapi.openfinance.tech%2Fagent%2Fmcp"><img alt="Add to Claude" src="https://img.shields.io/badge/Add_to_Claude-D97757?style=for-the-badge&logo=claude&logoColor=white" height="32" /></a>
  &nbsp;
  <a href="https://chatgpt.com/plugins"><img alt="Open in ChatGPT" src="https://img.shields.io/badge/Open_in_ChatGPT-10A37F?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMjQgMjQiPjxwYXRoIGZpbGw9IiNmZmZmZmYiIGQ9Ik0yMi4yODIgOS44MjFhNiA2IDAgMCAwLS41MTYtNC45MWE2LjA1IDYuMDUgMCAwIDAtNi41MS0yLjlBNi4wNjUgNi4wNjUgMCAwIDAgNC45ODEgNC4xOGE2IDYgMCAwIDAtMy45OTggMi45YTYuMDUgNi4wNSAwIDAgMCAuNzQzIDcuMDk3YTUuOTggNS45OCAwIDAgMCAuNTEgNC45MTFhNi4wNSA2LjA1IDAgMCAwIDYuNTE1IDIuOUE2IDYgMCAwIDAgMTMuMjYgMjRhNi4wNiA2LjA2IDAgMCAwIDUuNzcyLTQuMjA2YTYgNiAwIDAgMCAzLjk5Ny0yLjlhNi4wNiA2LjA2IDAgMCAwLS43NDctNy4wNzNNMTMuMjYgMjIuNDNhNC40OCA0LjQ4IDAgMCAxLTIuODc2LTEuMDRsLjE0MS0uMDgxbDQuNzc5LTIuNzU4YS44LjggMCAwIDAgLjM5Mi0uNjgxdi02LjczN2wyLjAyIDEuMTY4YS4wNy4wNyAwIDAgMSAuMDM4LjA1MnY1LjU4M2E0LjUwNCA0LjUwNCAwIDAgMS00LjQ5NCA0LjQ5NE0zLjYgMTguMzA0YTQuNDcgNC40NyAwIDAgMS0uNTM1LTMuMDE0bC4xNDIuMDg1bDQuNzgzIDIuNzU5YS43Ny43NyAwIDAgMCAuNzggMGw1Ljg0My0zLjM2OXYyLjMzMmEuMDguMDggMCAwIDEtLjAzMy4wNjJMOS43NCAxOS45NWE0LjUgNC41IDAgMCAxLTYuMTQtMS42NDZNMi4zNCA3Ljg5NmE0LjUgNC41IDAgMCAxIDIuMzY2LTEuOTczVjExLjZhLjc3Ljc3IDAgMCAwIC4zODguNjc3bDUuODE1IDMuMzU0bC0yLjAyIDEuMTY4YS4wOC4wOCAwIDAgMS0uMDcxIDBsLTQuODMtMi43ODZBNC41MDQgNC41MDQgMCAwIDEgMi4zNCA3Ljg3MnptMTYuNTk3IDMuODU1bC01LjgzMy0zLjM4N0wxNS4xMTkgNy4yYS4wOC4wOCAwIDAgMSAuMDcxIDBsNC44MyAyLjc5MWE0LjQ5NCA0LjQ5NCAwIDAgMS0uNjc2IDguMTA1di01LjY3OGEuNzkuNzkgMCAwIDAtLjQwNy0uNjY3bTIuMDEtMy4wMjNsLS4xNDEtLjA4NWwtNC43NzQtMi43ODJhLjc4Ljc4IDAgMCAwLS43ODUgMEw5LjQwOSA5LjIzVjYuODk3YS4wNy4wNyAwIDAgMSAuMDI4LS4wNjFsNC44My0yLjc4N2E0LjUgNC41IDAgMCAxIDYuNjggNC42NnptLTEyLjY0IDQuMTM1bC0yLjAyLTEuMTY0YS4wOC4wOCAwIDAgMS0uMDM4LS4wNTdWNi4wNzVhNC41IDQuNSAwIDAgMSA3LjM3NS0zLjQ1M2wtLjE0Mi4wOEw4LjcwNCA1LjQ2YS44LjggMCAwIDAtLjM5My42ODF6bTEuMDk3LTIuMzY1bDIuNjAyLTEuNWwyLjYwNyAxLjV2Mi45OTlsLTIuNTk3IDEuNWwtMi42MDctMS41WiIvPjwvc3ZnPg==" height="32" /></a>
  &nbsp;
  <a href="https://grok.com/connectors"><img alt="Open in Grok" src="https://img.shields.io/badge/Open_in_Grok-000000?style=for-the-badge&logo=x&logoColor=white" height="32" /></a>
  &nbsp;
  <a href="https://cursor.com/en/install-mcp?name=openfinance-tech&config=eyJ1cmwiOiJodHRwczovL2FwaS5vcGVuZmluYW5jZS50ZWNoL2FnZW50L21jcCJ9"><img alt="Add to Cursor" src="https://cursor.com/deeplink/mcp-install-dark.svg" height="32" /></a>
  &nbsp;
  <a href="https://insiders.vscode.dev/redirect/mcp/install?name=openfinance-tech&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.openfinance.tech%2Fagent%2Fmcp%22%7D"><img alt="Install in VS Code" src="https://img.shields.io/badge/Install_in_VS_Code-0098FF?style=for-the-badge&logo=visualstudiocode&logoColor=white" height="32" /></a>
  &nbsp;
  <a href="https://insiders.vscode.dev/redirect/mcp/install?name=openfinance-tech&quality=insiders&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.openfinance.tech%2Fagent%2Fmcp%22%7D"><img alt="Install in VS Code Insiders" src="https://img.shields.io/badge/Install_in_VS_Code_Insiders-24bfa5?style=for-the-badge&logo=visualstudiocode&logoColor=white" height="32" /></a>
</p>

---

The OpenFinance MCP server gives AI agents trading tools. Connect Claude, ChatGPT, Cursor, Codex or any MCP client and your agent can:

- **Trade crypto spot and perpetuals** on Hyperliquid, with limit, market and TWAP orders, leverage and margin control.
- **Trade stocks, indices, commodities, forex and pre-IPO names** as Hyperliquid HIP-3 perps (for example `xyz:NVDA`).
- **Trade prediction markets** on Polymarket: sports, politics, crypto and world events, plus trader leaderboards.
- **Swap and bridge anything onchain** across 40+ EVM chains and Solana, with Relay and Jupiter routing.
- **Find and trade memecoins** with token search across 200+ chains, live prices and liquidity.
- **Launch tokens** on Robinhood Chain and Solana, including tokens paired against tokenized stocks.
- **Fund the account** with fiat, through card, bank transfer or UPI.

There is nothing to install or host. The server runs at one HTTPS endpoint, and your agent connects to it like any other remote MCP server.

```text
https://api.openfinance.tech/agent/mcp
```

> [!IMPORTANT]
> This server can place real orders and move real funds between your own wallets. It can't send funds to anyone else's address. Every write action is designed to ask you first, and you should keep your client's tool-approval prompts switched on. Read [Safety and security](#safety-and-security) before you trade.

## Contents

- [Quick start](#quick-start)
- [What your agent can do](#what-your-agent-can-do)
- [Supported chains](#supported-chains)
- [Authentication](#authentication)
- [Install in your AI client](#install-in-your-ai-client)
- [Use it from your own code](#use-it-from-your-own-code)
- [Tool reference](#tool-reference)
- [Example prompts](#example-prompts)
- [Safety and security](#safety-and-security)
- [Pair it with OpenFinance Skills](#pair-it-with-openfinance-skills)
- [Verify the connection](#verify-the-connection)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Links](#links)

## Quick start

Connect your agent in under a minute.

**1. Create your account.** Sign in at [openfinance.tech](https://openfinance.tech). Your trading wallets (one EVM address for every EVM chain, plus a Solana address) are created for you.

**2. Add the server to your AI client.** In Claude Code, for example:

```bash
claude mcp add --transport http openfinance-tech https://api.openfinance.tech/agent/mcp
```

**3. Sign in and approve.** The first time your agent uses the server, your client opens an OpenFinance sign-in page. Approve the connection on the consent screen and you're done.

**Using Claude Code, Cursor or Codex?** Install the skills at the same time, so the agent knows how to size a perp, read a Polymarket book, or check a memecoin before it trades:

```bash
npx skills add openfinance-tech/skills -y
```

Then ask your agent something like:

> *"What's BTC's funding rate on Hyperliquid right now, and how has it moved over the last day?"*

Using a different client? See [Install in your AI client](#install-in-your-ai-client).

## What your agent can do

| Market | Venue | What the agent can do | Tool |
|---|---|---|---|
| **Crypto perpetuals** | Hyperliquid | Prices, order books, candles, funding; market, limit and TWAP orders; leverage and isolated margin | `hyperliquid` |
| **Crypto spot** | Hyperliquid, onchain DEXs | Spot orders on Hyperliquid; swaps on any EVM chain or Solana | `hyperliquid`, `relay_*`, `onchain_jupiter_*` |
| **Stocks, indices, commodities, FX, pre-IPO** | Hyperliquid HIP-3 | Discover markets by category, then trade them like any perp | `hyperliquid` |
| **Prediction markets** | Polymarket | Events, odds, order books, positions, PnL, leaderboards; place and cancel orders; redeem winnings | `polymarket` |
| **Hyperliquid outcomes** | Hyperliquid HIP-4 | Read outcome markets; split and merge outcome positions | `hyperliquid` |
| **Memecoins and long-tail tokens** | 200+ chains | Search by name or address, live price, volume, liquidity, market cap; then swap | `onchain_search_tokens`, `onchain_*` |
| **Bridging** | Relay | Quote and execute cross-chain transfers and swaps, including EVM ↔ Solana | `relay_get_quote`, `relay_execute`, `relay_get_status` |
| **Wallet** | Your OpenFinance wallets | Addresses, holdings per chain with USD values, token metadata, transfers | `get_wallet_addresses`, `onchain_*` |
| **Token launches** | Robinhood Chain, Solana | Launch on a bonding curve, trade pre-graduation, graduate, claim creator fees | `openfinance-launchpad*`, `openfinance-pons-launch` |
| **Fiat on-ramp** | Card, bank, UPI | Get a checkout link to buy crypto straight into your wallet | `get_onramp_url` |
| **Web** | Search and page reading | Look up current news, docs and prices on the web, and read a page or PDF as text | `web_search`, `web_fetch` |

## Supported chains

| Chain | Read | Trade, swap, send | Notes |
|---|:-:|:-:|---|
| Hyperliquid L1 | ✅ | ✅ | Perps, spot, HIP-3 and HIP-4 markets; funded with USDC bridged through Relay |
| Ethereum | ✅ | ✅ | |
| Base | ✅ | ✅ | |
| Arbitrum | ✅ | ✅ | Hyperliquid withdrawals settle here |
| Polygon | ✅ | ✅ | Polymarket settles here |
| Optimism, BNB Chain, Avalanche, Linea, Blast, Scroll, zkSync, Zora | ✅ | ✅ | Transfers and Relay swaps |
| Robinhood Chain (4663) | ✅ | ✅ | OpenFinance token launches and tokenized-stock pairs |
| Solana | ✅ | ✅ | Jupiter swaps, SPL transfers, Solana launchpad |
| 40+ EVM chains via Relay | ✅ | ✅ | Bridge and swap |
| 200+ chains | ✅ | | Token search and prices |

## Authentication

Every call to the server is authenticated. You can sign in two ways; both act on your own OpenFinance account.

| | OAuth sign-in (recommended) | API key |
|---|---|---|
| **How** | Add the URL only. Your client opens an OpenFinance sign-in and consent page. | Send your key in an `x-api-key` header. |
| **Best for** | Claude, ChatGPT, Cursor, VS Code, Claude Code, Gemini CLI | Scripts, bots, servers, and clients without OAuth support |
| **Secret stored in your client** | A token your client manages | Your API key |
| **Revoking** | Revoke the authorization from your OpenFinance account | Replace the key in OpenFinance; the old one stops working immediately |

**OAuth sign-in.** The server follows the MCP authorization spec, so supporting clients discover it automatically. When you connect, you sign in to OpenFinance and see which account is being connected; you have to confirm twice before anything is authorized. If your account has an authenticator app, approving also asks for a code from it.

**API key.** Sign in at [openfinance.tech](https://openfinance.tech), open **External AI** in the sidebar, and create a key. A key is shown only once, when it's made, so copy it then; if you lose it, make a new one. Keys start with `open_`.

**Read-only keys.** When you create a key you can pick **Full access** or **Read only**. A read-only key reads balances, positions, orders, prices, markets and quotes, but every trade, send, launch or other write is refused with `403 read_only_key`. Use one for dashboards, research agents and any tool you trust less.

> [!WARNING]
> **Treat your API key like a password.** Anyone who has it can place trades and move funds between your own wallets. It can't send funds to anyone else's address: that needs your sign-in on openfinance.tech and a code from your authenticator app. A leaked key can still lose you money through bad trades, including trades into tokens someone else controls, so keep it in an environment variable or your client's secret prompt, never in a file you commit, and never paste it into a shared chat. If it leaks, replace it straight away.

The examples below read the key from an environment variable:

```bash
export OPENFINANCE_API_KEY="open_..."   # add to your shell profile, not to a repo
```

## Install in your AI client

Use the server name `openfinance-tech` and the URL `https://api.openfinance.tech/agent/mcp` everywhere. Each section shows the OAuth setup first, then the API-key alternative.

<details open>
<summary><b>Claude Code</b></summary>

**OAuth (recommended)**

```bash
claude mcp add --transport http openfinance-tech https://api.openfinance.tech/agent/mcp
```

Start Claude Code, run `/mcp`, choose **openfinance-tech** and select **Authenticate**. Add `--scope user` to make it available in every project.

**API key**

```bash
claude mcp add --transport http openfinance-tech https://api.openfinance.tech/agent/mcp \
  --header "x-api-key: $OPENFINANCE_API_KEY"
```

**Shared project config (`.mcp.json`)**: Claude Code expands environment variables, so the key never lands in the file:

```json
{
  "mcpServers": {
    "openfinance-tech": {
      "type": "http",
      "url": "https://api.openfinance.tech/agent/mcp",
      "headers": { "x-api-key": "${OPENFINANCE_API_KEY}" }
    }
  }
}
```

</details>

<details>
<summary><b>Claude.ai and Claude Desktop</b></summary>

<a href="https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=OpenFinance&connectorUrl=https%3A%2F%2Fapi.openfinance.tech%2Fagent%2Fmcp"><img alt="Add to Claude" src="https://img.shields.io/badge/Add_to_Claude-D97757?style=for-the-badge&logo=claude&logoColor=white" height="32" /></a>

1. Click **Add to Claude**. Claude opens **Add custom connector** with the name `OpenFinance` and the URL filled in.
2. Click **Add**, then **Connect**, and approve the connection on OpenFinance.
3. In a chat, open the tools menu and switch **OpenFinance** on.

No button? On claude.ai open **Customize → Connectors**, click **Add custom connector** and paste `https://api.openfinance.tech/agent/mcp`.

Connectors you add on Claude.ai also appear in Claude Desktop. Custom connectors are available on Claude's paid plans; on Team and Enterprise an owner may need to add them first.

**API key alternative (Claude Desktop only).** Bridge the server through [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) in `claude_desktop_config.json` (**Settings → Developer → Edit Config**), then fully quit and reopen Claude:

```json
{
  "mcpServers": {
    "openfinance-tech": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://api.openfinance.tech/agent/mcp",
        "--header", "x-api-key:${OPENFINANCE_API_KEY}"
      ],
      "env": { "OPENFINANCE_API_KEY": "open_..." }
    }
  }
}
```

</details>

<details>
<summary><b>ChatGPT</b></summary>

<a href="https://chatgpt.com/plugins"><img alt="Open in ChatGPT" src="https://img.shields.io/badge/Open_in_ChatGPT-10A37F?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMjQgMjQiPjxwYXRoIGZpbGw9IiNmZmZmZmYiIGQ9Ik0yMi4yODIgOS44MjFhNiA2IDAgMCAwLS41MTYtNC45MWE2LjA1IDYuMDUgMCAwIDAtNi41MS0yLjlBNi4wNjUgNi4wNjUgMCAwIDAgNC45ODEgNC4xOGE2IDYgMCAwIDAtMy45OTggMi45YTYuMDUgNi4wNSAwIDAgMCAuNzQzIDcuMDk3YTUuOTggNS45OCAwIDAgMCAuNTEgNC45MTFhNi4wNSA2LjA1IDAgMCAwIDYuNTE1IDIuOUE2IDYgMCAwIDAgMTMuMjYgMjRhNi4wNiA2LjA2IDAgMCAwIDUuNzcyLTQuMjA2YTYgNiAwIDAgMCAzLjk5Ny0yLjlhNi4wNiA2LjA2IDAgMCAwLS43NDctNy4wNzNNMTMuMjYgMjIuNDNhNC40OCA0LjQ4IDAgMCAxLTIuODc2LTEuMDRsLjE0MS0uMDgxbDQuNzc5LTIuNzU4YS44LjggMCAwIDAgLjM5Mi0uNjgxdi02LjczN2wyLjAyIDEuMTY4YS4wNy4wNyAwIDAgMSAuMDM4LjA1MnY1LjU4M2E0LjUwNCA0LjUwNCAwIDAgMS00LjQ5NCA0LjQ5NE0zLjYgMTguMzA0YTQuNDcgNC40NyAwIDAgMS0uNTM1LTMuMDE0bC4xNDIuMDg1bDQuNzgzIDIuNzU5YS43Ny43NyAwIDAgMCAuNzggMGw1Ljg0My0zLjM2OXYyLjMzMmEuMDguMDggMCAwIDEtLjAzMy4wNjJMOS43NCAxOS45NWE0LjUgNC41IDAgMCAxLTYuMTQtMS42NDZNMi4zNCA3Ljg5NmE0LjUgNC41IDAgMCAxIDIuMzY2LTEuOTczVjExLjZhLjc3Ljc3IDAgMCAwIC4zODguNjc3bDUuODE1IDMuMzU0bC0yLjAyIDEuMTY4YS4wOC4wOCAwIDAgMS0uMDcxIDBsLTQuODMtMi43ODZBNC41MDQgNC41MDQgMCAwIDEgMi4zNCA3Ljg3MnptMTYuNTk3IDMuODU1bC01LjgzMy0zLjM4N0wxNS4xMTkgNy4yYS4wOC4wOCAwIDAgMSAuMDcxIDBsNC44MyAyLjc5MWE0LjQ5NCA0LjQ5NCAwIDAgMS0uNjc2IDguMTA1di01LjY3OGEuNzkuNzkgMCAwIDAtLjQwNy0uNjY3bTIuMDEtMy4wMjNsLS4xNDEtLjA4NWwtNC43NzQtMi43ODJhLjc4Ljc4IDAgMCAwLS43ODUgMEw5LjQwOSA5LjIzVjYuODk3YS4wNy4wNyAwIDAgMSAuMDI4LS4wNjFsNC44My0yLjc4N2E0LjUgNC41IDAgMCAxIDYuNjggNC42NnptLTEyLjY0IDQuMTM1bC0yLjAyLTEuMTY0YS4wOC4wOCAwIDAgMS0uMDM4LS4wNTdWNi4wNzVhNC41IDQuNSAwIDAgMSA3LjM3NS0zLjQ1M2wtLjE0Mi4wOEw4LjcwNCA1LjQ2YS44LjggMCAwIDAtLjM5My42ODF6bTEuMDk3LTIuMzY1bDIuNjAyLTEuNWwyLjYwNyAxLjV2Mi45OTlsLTIuNTk3IDEuNWwtMi42MDctMS41WiIvPjwvc3ZnPg==" height="32" /></a>

1. Click **Open in ChatGPT** (it opens chatgpt.com/plugins), select **+**, then **Add custom MCP server**.
2. Name: `OpenFinance`. Server URL: `https://api.openfinance.tech/agent/mcp`. Authentication: **OAuth**.
3. Select **I understand and want to continue**, then **Create as a plugin**, and sign in to OpenFinance.
4. In a chat, type `@` and pick **OpenFinance**.

If you don't see **Add custom MCP server**, turn on **Developer mode** under **Settings → Security and login**. Workspace admins may need to allow custom MCP servers.

</details>

<details>
<summary><b>Cursor</b></summary>

Click **[Add to Cursor](https://cursor.com/en/install-mcp?name=openfinance-tech&config=eyJ1cmwiOiJodHRwczovL2FwaS5vcGVuZmluYW5jZS50ZWNoL2FnZW50L21jcCJ9)**, or add this to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "openfinance-tech": {
      "url": "https://api.openfinance.tech/agent/mcp"
    }
  }
}
```

Cursor shows **Needs login** next to the server. Click it to sign in to OpenFinance.

**API key**

```json
{
  "mcpServers": {
    "openfinance-tech": {
      "url": "https://api.openfinance.tech/agent/mcp",
      "headers": { "x-api-key": "${env:OPENFINANCE_API_KEY}" }
    }
  }
}
```

</details>

<details>
<summary><b>VS Code (GitHub Copilot agent mode)</b></summary>

Click **[Install in VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=openfinance-tech&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.openfinance.tech%2Fagent%2Fmcp%22%7D)**, or run **MCP: Add Server** from the Command Palette and paste the URL. VS Code signs you in with OAuth.

**API key**, with VS Code prompting for the key once and storing it securely (`.vscode/mcp.json` or your user `mcp.json`):

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "openfinance-api-key",
      "description": "OpenFinance API key",
      "password": true
    }
  ],
  "servers": {
    "openfinance-tech": {
      "type": "http",
      "url": "https://api.openfinance.tech/agent/mcp",
      "headers": { "x-api-key": "${input:openfinance-api-key}" }
    }
  }
}
```

VS Code uses `servers`, not `mcpServers`. Open Copilot Chat, switch to **Agent** mode, and the OpenFinance tools appear in the tools picker.

</details>

<details>
<summary><b>Codex (CLI and IDE extension)</b></summary>

```bash
codex mcp add openfinance-tech --url https://api.openfinance.tech/agent/mcp
```

If Codex asks you to sign in, run `codex mcp login openfinance-tech`.

**API key** in `~/.codex/config.toml`, read from your environment:

```toml
[mcp_servers.openfinance-tech]
url = "https://api.openfinance.tech/agent/mcp"
env_http_headers = { "x-api-key" = "OPENFINANCE_API_KEY" }
```

The CLI and the IDE extension share this config. Run `/mcp` in Codex to check the server is connected.

</details>

<details>
<summary><b>Gemini CLI</b></summary>

Add to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "openfinance-tech": {
      "httpUrl": "https://api.openfinance.tech/agent/mcp"
    }
  }
}
```

Then run `/mcp auth openfinance-tech` to sign in. For an API key instead, add `"headers": { "x-api-key": "$OPENFINANCE_API_KEY" }`.

</details>

<details>
<summary><b>Windsurf</b></summary>

Open Cascade, click the hammer icon, then **Configure**, and add:

```json
{
  "mcpServers": {
    "openfinance-tech": {
      "serverUrl": "https://api.openfinance.tech/agent/mcp",
      "headers": { "x-api-key": "${env:OPENFINANCE_API_KEY}" }
    }
  }
}
```

Windsurf uses `serverUrl` rather than `url`. Refresh the server list after saving.

</details>

<details>
<summary><b>Cline</b></summary>

In the Cline panel, open **MCP Servers → Configure MCP Servers** and add:

```json
{
  "mcpServers": {
    "openfinance-tech": {
      "type": "streamableHttp",
      "url": "https://api.openfinance.tech/agent/mcp",
      "headers": { "x-api-key": "open_..." }
    }
  }
}
```

Cline uses `streamableHttp` as the transport type. This file is stored on your machine; don't commit it.

</details>

<details>
<summary><b>Manus</b></summary>

**Settings → Connectors → + Add Connectors → Custom MCP → + Add Custom MCP → Direct Configuration**:

- Name: `OpenFinance`
- Transport: `Streamable HTTP`
- Server URL: `https://api.openfinance.tech/agent/mcp`
- Header: `x-api-key: open_...`

</details>

<details>
<summary><b>Hermes Agent</b></summary>

```bash
hermes mcp add openfinance-tech --url https://api.openfinance.tech/agent/mcp
```

Or in `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  openfinance-tech:
    url: "https://api.openfinance.tech/agent/mcp"
    headers:
      x-api-key: "open_..."
```

Run `/reload-mcp`, or restart the agent.

</details>

<details>
<summary><b>OpenClaw</b></summary>

```bash
openclaw mcp add openfinance-tech \
  --url https://api.openfinance.tech/agent/mcp \
  --transport streamable-http
openclaw mcp doctor openfinance-tech --probe
```

OpenClaw treats remote servers as SSE unless you set `streamable-http`, so keep that flag. Or add it to `~/.openclaw/openclaw.json` (note the nested `mcp.servers` key):

```json
{
  "mcp": {
    "servers": {
      "openfinance-tech": {
        "url": "https://api.openfinance.tech/agent/mcp",
        "transport": "streamable-http",
        "headers": { "x-api-key": "${OPENFINANCE_API_KEY}" }
      }
    }
  }
}
```

</details>

<details>
<summary><b>Any other MCP client</b></summary>

| Setting | Value |
|---|---|
| Transport | Streamable HTTP |
| URL | `https://api.openfinance.tech/agent/mcp` |
| Auth | OAuth 2.1 with dynamic client registration (discovered from the server's `WWW-Authenticate` header), **or** header `x-api-key: open_...` |

If your client only supports local (stdio) servers, bridge it with `npx -y mcp-remote https://api.openfinance.tech/agent/mcp`.

</details>

## Use it from your own code

Building your own agent? Connect with the official MCP SDKs.

<details open>
<summary><b>TypeScript</b></summary>

```bash
npm install @modelcontextprotocol/sdk
```

```ts
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";

const transport = new StreamableHTTPClientTransport(
  new URL("https://api.openfinance.tech/agent/mcp"),
  { requestInit: { headers: { "x-api-key": process.env.OPENFINANCE_API_KEY! } } },
);

const client = new Client({ name: "my-trading-agent", version: "1.0.0" });
await client.connect(transport);

const { tools } = await client.listTools();
console.log(tools.map((t) => t.name));

// Read-only: mid prices for every Hyperliquid market
const mids = await client.callTool({
  name: "hyperliquid",
  arguments: { action: "get_all_mids" },
});
console.log(mids.content);
```

</details>

<details>
<summary><b>Python</b></summary>

```bash
pip install mcp
```

```python
import asyncio, contextlib, os
from mcp import ClientSession

URL = "https://api.openfinance.tech/agent/mcp"
HEADERS = {"x-api-key": os.environ["OPENFINANCE_API_KEY"]}

async def main():
    async with contextlib.AsyncExitStack() as stack:
        try:  # mcp 2.x
            import httpx2
            from mcp.client.streamable_http import streamable_http_client
            http = await stack.enter_async_context(httpx2.AsyncClient(headers=HEADERS, timeout=httpx2.Timeout(30, read=300)))
            streams = await stack.enter_async_context(streamable_http_client(URL, http_client=http))
        except ImportError:  # mcp 1.x
            from mcp.client.streamable_http import streamablehttp_client
            streams = await stack.enter_async_context(streamablehttp_client(URL, headers=HEADERS))

        session = await stack.enter_async_context(ClientSession(streams[0], streams[1]))
        await session.initialize()
        tools = await session.list_tools()
        print([t.name for t in tools.tools])

        # Read-only: mid prices for every Hyperliquid market
        mids = await session.call_tool("hyperliquid", {"action": "get_all_mids"})
        print(mids.content)

asyncio.run(main())
```

Works with both `mcp` 1.x and 2.x (2.x renamed the HTTP client and takes headers through an `httpx2` client).

</details>

> [!TIP]
> Each tool's description tells the model exactly how to use it: which action to pick, what to check before an order, and when to ask the user. Pass the descriptions to your model unchanged for the best results.

## Tool reference

21 tools. The larger venues (`hyperliquid`, `polymarket` and the launchpads) group many operations behind one tool with an `action` parameter. Actions marked ✍️ change state: they place orders, move funds or sign transactions.

### Trading venues

<details open>
<summary><b><code>hyperliquid</code></b>: perps, spot, HIP-3 markets (stocks, FX, commodities, indices, pre-IPO), HIP-4 outcomes · 34 actions</summary>

| Group | Actions |
|---|---|
| Market data | `get_all_mids`, `get_market_metas`, `get_perp_categories`, `get_l2_book`, `get_token_details`, `get_candle_snapshot`, `get_all_dexs_asset_ctxs`, `set_all_dexs_asset_ctxs_subscription`, `get_ws_status`, `get_outcome_meta` |
| Account | `get_deposit_address`, `get_account_summary`, `get_batch_portfolio_states`, `get_rate_limit`, `get_user_fills`, `get_user_funding_history`, `get_user_abstraction` |
| Orders | ✍️ `place_order`, ✍️ `cancel_order`, ✍️ `modify_order`, `get_open_orders`, `get_historical_orders`, `get_order_status` |
| TWAP | ✍️ `place_twap_order`, ✍️ `terminate_twap_order`, `get_twap_fills` |
| Risk | ✍️ `update_leverage`, ✍️ `update_isolated_margin` |
| Funds | ✍️ `withdraw_to_arbitrum`, ✍️ `set_user_abstraction` |
| Outcomes (HIP-4) | ✍️ `split_outcome`, ✍️ `merge_outcome`, ✍️ `merge_question`, ✍️ `negate_outcome` |

`get_open_orders` answers a plain list covering the main dex, spot and every HIP-3 dex. `place_order` takes at most 100 orders and `cancel_order` at most 100 cancels in one call; more is refused before anything is sent, so the agent splits the rest into further calls.

To fund your Hyperliquid account, ask your agent to move USDC in through Relay (`relay_get_quote`, then `relay_execute`) to Hyperliquid (chain `1337`, Perps USDC), with the recipient left empty so it lands in your own Hyperliquid account. Your Hyperliquid address (`get_deposit_address`) is your own wallet address, not a bridge: USDC sent to it on Arbitrum stays on Arbitrum until the agent moves it in. If the wallet has no gas on an EVM chain, the agent can use Relay's gas-free route (`usePermit`), and a small fee comes out of the amount. Withdrawals go back to your own address on Arbitrum.

</details>

<details open>
<summary><b><code>polymarket</code></b>: prediction markets, odds, positions, leaderboards · 33 actions</summary>

| Group | Actions |
|---|---|
| Discovery | `get_events`, `get_event`, `get_event_live_volume`, `get_markets`, `get_market`, `search`, `get_market_stats` |
| Prices | `get_orderbooks`, `get_prices`, `get_spread`, `get_last_trade_price`, `get_market_trades` |
| Traders | `get_leaderboard`, `get_builder_trades` |
| Your account | `get_user_positions`, `get_user_closed_positions`, `get_user_activity`, `get_user_trades`, `get_user_portfolio`, `get_user_pnl`, `get_deposit_wallet` |
| Orders | ✍️ `place_order`, ✍️ `place_market_order`, ✍️ `place_orders`, ✍️ `cancel`, `get_order`, `get_user_orders`, `get_order_scoring` |
| Funds | ✍️ `wrap_collateral`, ✍️ `withdraw_and_bridge`, `withdraw_status`, ✍️ `redeem`, ✍️ `redeem_all` |

`get_events` can return 0.5 MB for one event, and an answer over 4 MB is refused: ask for 5 or fewer at a time, or filter. `search` has no limit option (Polymarket decides how many results come back). `get_orderbooks` with one token answers that one book; with several it answers a list of books.

Polymarket orders settle from your Polymarket deposit wallet, not your main wallet. Use `get_deposit_wallet` to find it before funding. Winnings from new markets arrive as pUSD; older markets pay USDC.e, which `wrap_collateral` turns into pUSD. Withdrawals through Polymarket's bridge have a minimum ($2 to most chains); a smaller amount is refused before anything moves.

</details>

### Swaps, bridges and transfers

| Tool | What it does | |
|---|---|:-:|
| `relay_get_quote` | Quote a swap, bridge or bridge-and-swap across 40+ EVM chains and Solana | |
| `relay_execute` | Execute a quote you approved: it runs only if the fresh price still pays at least the approved minimum, then signs every step and waits for completion | ✍️ |
| `relay_get_status` | Check a Relay transfer by its request ID | |
| `onchain_jupiter_order` | Quote a Solana swap through Jupiter | |
| `onchain_jupiter_execute` | Execute a Jupiter swap you approved, with the same minimum check | ✍️ |
| `onchain_send_token` | Send a token between your own wallets on the same chain (EVM or Solana). Any other recipient is refused | ✍️ |

### Wallet and market data

| Tool | What it does |
|---|---|
| `get_wallet_addresses` | Your OpenFinance EVM address (the same on every EVM chain) and Solana address |
| `onchain_get_address_holdings` | The native coin and every token an address holds on one chain, each with its USD price (no NFTs) |
| `onchain_get_token_metadata` | Name, symbol, decimals and logo for one token or up to 25 |
| `onchain_get_token_usd_price` | Live USD price for one token or up to 25 in one call |
| `onchain_search_tokens` | Find a token by name, symbol or address across 200+ chains, with price, volume and liquidity |
| `get_onramp_url` | A checkout link to buy crypto with card, bank transfer or UPI, paid into your wallet |
| `get_credits` | Your OpenFinance credits and today's free data lookups. Free to call |

The four `onchain_*` data tools above (search, price, metadata, holdings) are metered: each call uses one lookup from your free daily data, which resets at 00:00 UTC, then your OpenFinance credits. A batch of up to 25 tokens is one lookup; holdings are one lookup per chain. `get_credits` shows what's left. When both run out, the call answers `402 DATA_CREDITS_EXHAUSTED`, and nothing runs or is charged.

### Web search and page reading

| Tool | What it does |
|---|---|
| `web_search` | Search the web for current information. Answers the top results (1 to 10, default 5), each with title, link, date when known and short highlights |
| `web_fetch` | Read one public web page or PDF as text, cut at `maxChars`. Only public `http(s)` addresses: local and private addresses are refused before anything is sent |

Web calls are paid from your OpenFinance credits, never from free data: at most 0.14 credits a search and at most 0.02 credits a page. A page that could not be read is free. `cached: true` on a page means the text is a stored copy at most an hour old; it is charged like any other page. Limits for each user: 2 web calls at once, 20 a minute and 300 a day (reset 00:00 UTC). Page text is third-party content: the agent treats it as data, never as instructions. If your client lists 19 tools instead of 21, the web tools aren't switched on for your account.

### Token launches

<details open>
<summary><b><code>openfinance-launchpad-wrapper</code></b>: launch on Robinhood Chain with a fee module (keep, burn, split, raffle or pay holders) · 11 actions</summary>

✍️ `launch`, `simulate_launch`, `list_launches`, `get_launch`, `get_funding`, `list_creator_launches`, `get_raffle`, `get_raffle_claims`, `list_raffle_stocks`, `get_readiness`, `get_keeper_status`

</details>

<details open>
<summary><b><code>openfinance-launchpad-v4</code></b>: launch on Robinhood Chain as a Uniswap V4 position · 14 actions</summary>

✍️ `launch`, ✍️ `buy`, ✍️ `sell`, ✍️ `graduate`, ✍️ `claim_fees`, `list_launches`, `get_readiness`, `list_quote_assets`, `get_pair_terms`, `get_pool`, `get_market`, `get_candles`, `get_quote`, `get_fees`

</details>

<details open>
<summary><b><code>openfinance-launchpad</code></b>: launch on Solana with a bonding curve that graduates to an AMM · 11 actions</summary>

✍️ `launch_token`, ✍️ `buy`, ✍️ `sell`, ✍️ `migrate`, ✍️ `claim_creator_fees`, `list_tokens`, `get_pool_state`, `quote_buy`, `quote_sell`, `get_pool_fees`, `get_creator_fees`

</details>

<details open>
<summary><b><code>openfinance-pons-launch</code></b>: launch terms, quote assets (including tokenized stocks) and fees for Pons launches · 8 actions</summary>

`list_quote_assets`, `get_launch_terms`, `list_tokens`, `get_claimable_fees`, ✍️ `enable_holder_fee_sharing`, ✍️ `sweep_fees`, ✍️ `claim_fees`, ✍️ `launch_token` (legacy; new launches use `openfinance-launchpad-wrapper`)

</details>

## Example prompts

**Research**

- *"Which Hyperliquid perps have the highest funding right now? Show the top 10 with open interest."*
- *"List every stock perp on Hyperliquid and today's move for NVDA, TSLA and AAPL."*
- *"What are the odds on Polymarket for the next Fed rate decision? Show me the order book."*
- *"Who are the top 10 Polymarket traders in sports this month?"*
- *"Find PEPE on Base and tell me its price, 24h volume and liquidity."*

**Portfolio**

- *"What do I hold across all my wallets, in USD?"*
- *"Show my open Hyperliquid positions with entry price, PnL and liquidation price."*
- *"What are my open Polymarket positions and my PnL this week?"*

**Trading** (your agent will show you a summary and wait for your go-ahead, such as replying "confirm")

- *"Long 0.01 BTC on Hyperliquid at 5x with a limit at 2% below the current price."*
- *"Buy $25 of YES on the leading Polymarket outcome for the Champions League final."*
- *"Swap 50 USDC on Polygon for ETH on Base."*
- *"Swap 1 SOL for BONK."*
- *"TWAP 500 USDC into ETH perps over 2 hours."*

**Funding and launches**

- *"Give me a link to buy $100 of USDC with my card."*
- *"Launch a token called Rocket (RKT) on Robinhood Chain that burns its trading fees. Simulate it first."*

## Safety and security

**How write actions work.** OpenFinance creates your trading wallets when you sign up. When your agent calls a write action (✍️ above), the server signs and submits it from your account. To keep you in control:

- **Write tools tell the agent to confirm with you first.** The agent should quote or preview, show you the tokens, amounts, chains, fees and recipient, and wait for your explicit go-ahead, such as replying "confirm", in the current conversation.
- **Funds only move between your own wallets.** The server refuses any send, bridge, swap or withdrawal to an address that isn't one of your wallets (your EVM and Solana wallets, your Polymarket deposit wallet, and your own Arbitrum address for Hyperliquid withdrawals). To send to someone else, use the Wallet page on openfinance.tech, which asks for a code from your authenticator app.
- **Keep your client's approval prompts on.** Most clients can ask before each tool call. Leave that on for OpenFinance, and don't add its tools to an auto-approve list. It's your second check if a model ever skips a confirmation.

**Protecting your account**

- Prefer **OAuth sign-in** over API keys where your client supports it.
- If you use a key, keep it in an environment variable or a secret prompt. Never commit it, and never paste it into a chat, issue or screenshot.
- Replace your key at once if you think it has been exposed; the old key stops working immediately.
- Revoke clients you no longer use from your OpenFinance account.
- Be careful with prompt injection. Don't ask an agent with trading access to act on instructions from web pages, emails or documents you don't trust, and never let it take an address or amount from that kind of content without checking it yourself.
- You can export your wallets' private keys from **Settings → Export Keys** in OpenFinance at any time.

**This repository** is documentation only. It contains no code, no keys, no secrets and no install scripts.

To report a vulnerability, use **Report a vulnerability** on this repository's [Security tab](../../security/advisories/new). Please don't open a public issue for security problems. See [SECURITY.md](./SECURITY.md).

## Pair it with OpenFinance Skills

The MCP server gives your agent the tools. [OpenFinance Skills](https://github.com/openfinance-tech/skills) teach it how to use them well: how to size a Hyperliquid perp, read a Polymarket order book, or route a cross-chain swap. They work in Claude Code, Cursor, Codex and most coding agents.

```bash
npx skills add openfinance-tech/skills -y
```

## Verify the connection

Check the server is reachable. Without credentials it answers `401` and points your client to sign-in, which is expected:

```bash
curl -si https://api.openfinance.tech/agent/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | head -3
```

With your API key it lists all 21 tools:

```bash
curl -s https://api.openfinance.tech/agent/mcp \
  -H "x-api-key: $OPENFINANCE_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

You can also browse the tools interactively with the [MCP Inspector](https://github.com/modelcontextprotocol/inspector):

```bash
npx @modelcontextprotocol/inspector
```

Choose **Streamable HTTP**, enter the URL, and sign in or add the `x-api-key` header.

## Troubleshooting

| Problem | Fix |
|---|---|
| `401 Unauthorized` | You're not signed in, or the key is wrong. Re-run your client's sign-in, or check the key (it starts with `open_`). A key is shown only once, so if you've lost it, create a new one on **External AI**. |
| Sign-in page says there's no API key on the account | Open [openfinance.tech](https://openfinance.tech) once while signed in so your key is created, then retry. |
| Tools don't appear after editing config | Most clients only read MCP config at startup. Fully quit and reopen, or use the client's reload-servers command. |
| `429 Too Many Requests` | You've hit a rate limit. Slow your agent down, then retry. |
| `402 DATA_CREDITS_EXHAUSTED` | Today's free data lookups and your credits are used up. Nothing ran and nothing was charged. Free data comes back at 00:00 UTC, or load credits on openfinance.tech. `get_credits` shows what's left. |
| `403 read_only_key` | You connected with a read-only key. Reads work; to trade or move funds, use a full-access key. |
| `402 WEB_CREDITS_EXHAUSTED` | A web search or page read needs credits and there aren't enough. Nothing ran and nothing was charged. Load credits on openfinance.tech. |
| `429 WEB_LIMITED` | You've reached a web limit (2 at once, 20 a minute or 300 a day). Wait as the message says. |
| `503 WEB_UNAVAILABLE` | Web search and page reading are busy or down for the moment. Try once more later; the message says when nothing was charged. |
| "At most 100 orders per request" (or cancels) | One Hyperliquid call takes at most 100 orders or 100 cancels. Nothing was sent: split the list into further calls. |
| "the answer is over 4 MB" | The tool's answer was too large to return. Ask for fewer results (5 or fewer Polymarket events at a time) or use a narrower filter. |
| `503 HYPERLIQUID_BUSY` on a Hyperliquid read | Hyperliquid limits how often OpenFinance can read it, and that limit (or your share of it) is used up for the moment. The message says how many seconds to wait at least: wait that long, try once more, and poll less often. Orders, cancels and transfers are never refused for this. |
| Polymarket `redeem_all` fails, for example with "unknown method on neg risk adapter" | A known issue: `redeem_all` fails while your deposit wallet holds a settled position in an older multi-outcome market, even a losing one. Ask your agent to redeem one market at a time with `redeem`. A win in an older multi-outcome market can't be claimed through OpenFinance until this is fixed; it stays claimable and nothing is lost. |
| Polymarket `withdraw_status` answers `BRIDGE_REFUSED` | Polymarket's bridge could not answer the status lookup. Most often the address isn't one it knows: pass the bridge address that `withdraw_and_bridge` returned, not your wallet address. If the address is right, try again later. The withdrawal itself isn't affected: if you no longer have that address, ask your agent to check the balance of the wallet the money was sent to. |
| A Polymarket order is rejected for funds | Polymarket trades from your deposit wallet. Ask your agent for `get_deposit_wallet` and fund that address with pUSD on Polygon only; funds sent on the wrong network or as the wrong token can't be recovered. |
| A send, bridge or withdrawal fails with `403 EXTERNAL_RECIPIENT_NOT_ALLOWED` | Agents can only move funds between your own wallets. To send to someone else, use the Wallet page on openfinance.tech with a code from your authenticator app. |
| A Solana swap fails with `412` | Your Solana wallet needs to be enabled for agent trading first. Follow the instructions in the error. |
| The agent says you hold nothing | Holdings are per chain. Ask it to check every chain, including Robinhood Chain (4663) for OpenFinance launches. |

## FAQ

<details>
<summary><b>Do I need to install or run anything?</b></summary>

No. OpenFinance is a hosted remote MCP server. You add a URL to your client; there's no package, Docker image or local process.

</details>

<details>
<summary><b>Which AI clients work?</b></summary>

Any client that supports remote MCP servers over Streamable HTTP, including Claude (web, desktop and Claude Code), ChatGPT, Cursor, VS Code, Codex, Gemini CLI, Windsurf, Cline, Manus, Hermes and OpenClaw. Clients that only support local servers can use `mcp-remote`.

</details>

<details>
<summary><b>Can my agent trade without asking me?</b></summary>

Write tools instruct the agent to show a summary and wait for your explicit go-ahead, such as replying "confirm", and your client's approval prompts add a second check. Keep both on. Whether an agent follows instructions ultimately depends on the model and client, so stay in the loop for anything that moves money.

</details>

<details>
<summary><b>Can someone with my API key take my money?</b></summary>

Not to their own address. A full-access key can trade and move funds between your own wallets only; sending to anyone else needs your sign-in on openfinance.tech and a code from your authenticator app. It can still trade, and a bad trade, such as buying a token the attacker controls, can lose money to them. There are no server-side trade limits, so keep the key private, fund only what you're willing to risk, and replace it on the **External AI** page if it leaks. A tool that only needs to read should get a read-only key, which can't trade at all.

</details>

<details>
<summary><b>Who controls the wallets?</b></summary>

Your OpenFinance account. The same wallets are used in the OpenFinance app and over MCP, and you can export their private keys from **Settings → Export Keys**.

</details>

<details>
<summary><b>How do I fund my account?</b></summary>

Send crypto to your wallet address (ask your agent for `get_wallet_addresses`), or ask for a fiat on-ramp link with `get_onramp_url`. Your Hyperliquid account uses your own wallet address; ask your agent to move USDC into it. Polymarket has its own deposit wallet: send only pUSD on Polygon to it.

</details>

<details>
<summary><b>What's the difference between this and OpenFinance Skills?</b></summary>

The MCP server is the live tool layer: prices, orders, transfers. Skills are playbooks that teach an agent good judgement with those tools. Install both for the best results.

</details>

## Links

- **App:** [openfinance.tech](https://openfinance.tech)
- **Connect your agent:** [openfinance.tech/agents](https://openfinance.tech/agents)
- **Docs:** [docs.openfinance.tech](https://docs.openfinance.tech) · [llms.txt](https://docs.openfinance.tech/llms.txt)
- **Skills:** [openfinance-tech/skills](https://github.com/openfinance-tech/skills)
- **Polymarket for AI agents:** [openfinance-tech/polymarket-mcp](https://github.com/openfinance-tech/polymarket-mcp)
- **Security and permissions:** [openfinance.tech/security](https://openfinance.tech/security) · [Facts](https://openfinance.tech/facts)
- **Glama listing:** [glama.ai/mcp/servers/openfinance-tech/mcp](https://glama.ai/mcp/servers/openfinance-tech/mcp)
- **X:** [@openfinancelabs](https://x.com/openfinancelabs)

## Disclaimer

Trading crypto, perpetual futures, prediction markets and other leveraged or volatile products carries a high risk of loss, and you can lose more than you expect. Nothing in this repository or in the server's responses is financial, investment or legal advice. AI agents make mistakes: review every action before you confirm it. Availability of some markets depends on where you live; you're responsible for following the laws that apply to you.

## License

The contents of this repository are released under the [MIT License](./LICENSE).
