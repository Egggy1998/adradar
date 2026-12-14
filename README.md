# AdRadar MCP: Meta Ads Radar MCP server

[![M8ven Score](https://m8ven.ai/badge/mcp/egggy1998-adradar-ojtm4a?v=3a24061e99fa17af6aed90452a8651c0)](https://m8ven.ai/mcp/egggy1998-adradar-ojtm4a?s=readme)

<img src="assets/adradar-logo.svg" alt="AdRadar" height="48">

Competitor ad research inside your AI agent. Ask Claude, ChatGPT, Cursor or n8n which Facebook and Instagram ads your competitors keep running in the Meta Ad Library, and get them ranked by Winning Score v2 (run time, creative reuse and copy signals) and explained. No Meta access token or ad account needed.

- **Website:** https://adradarmcp.cloud/en/?utm_source=github&utm_medium=directory&utm_campaign=launch_w1
- **MCP endpoint (Streamable HTTP):** `https://adradarmcp.cloud/mcp`
- **Auth:** OAuth 2.1 (claude.ai, ChatGPT) or `Authorization: Bearer <your API key>` (or `?key=<your API key>` for clients that only accept a URL)
- **Pricing:** $0.05 per scan. 3 free scans when you sign in with Google. Packs: $3 for 60 scans (trial), $5 for 100, $10 for 200, $25 for 600, $50 for 1,400. Credits never expire. Failed or empty scans are refunded automatically.
- **Coverage:** the public Meta Ad Library (Facebook, Instagram) by keyword and country. A domain's Google ads can also be listed.

> This repository holds the public listing (README + `server.json`) for directories and the MCP Registry. AdRadar is a hosted service; the server code is not open source.

## Tools
| Tool | What it does | Cost |
|---|---|---|
| `ad_radar_spy` | Search the public Meta Ad Library by keyword and country. Returns active ads with run time, creative reuse, hook type, angle, audience, CTA strength, urgency, price, guarantee and social proof signals. Default country: US. | 1 credit |
| `ad_radar_google` | A domain's or advertiser's Google ads (Search, Display, YouTube) from the Google Ads Transparency Center, with first shown, last shown and days running. | 1 credit |
| `ad_radar_evaluate` | Score any ad copy on a 10-dimension marketing matrix, no scraping. | 1 credit |
| `ad_radar_balance` | Remaining credits. | Free |

## Setup
**Hermes Agent:** `hermes plugins install adradar-mcp`, then `hermes mcp login adradar` to sign in. Package: [`hermes-plugin/`](hermes-plugin/).

**Claude (claude.ai / desktop) and ChatGPT:** add a custom connector with URL `https://adradarmcp.cloud/mcp` and sign in when prompted (OAuth 2.1). You can also use `https://adradarmcp.cloud/mcp?key=<your API key>`.

**Claude Code:**
```bash
claude mcp add --transport http adradar https://adradarmcp.cloud/mcp --header "Authorization: Bearer <your API key>"
```

**Cursor / Windsurf / any MCP client (`mcp.json`):**
```json
{
  "mcpServers": {
    "adradar": {
      "url": "https://adradarmcp.cloud/mcp",
      "headers": { "Authorization": "Bearer <your API key>" }
    }
  }
}
```

Get a key: https://adradarmcp.cloud/en/pay?provider=polar&plan=test&utm_source=github&utm_medium=directory&utm_campaign=launch_w1

## Example prompts
- "Find the longest-running protein powder ads in the US and group them by angle."
- "Compare the hooks of my top 3 competitors' active ads and suggest 5 angles nobody is using."
- "Score this ad copy and tell me what to fix before I launch it."
- "What Google ads is nike.com running right now?"

## Pay per call over x402 (no account, no API key)
Agents that hold USDC can skip sign-up and pay each call directly:

| What | Value |
|---|---|
| Spec | https://adradarmcp.cloud/openapi.json (OpenAPI 3.1) |
| Endpoints | `POST https://adradarmcp.cloud/v1/ads/spy`, `/v1/ads/evaluate`, `/v1/ads/google` |
| Price | $0.01 USDC per call, `scheme: exact` |
| Chains | Base, Polygon, Arbitrum, Optimism, Avalanche |
| Challenge | HTTP 402 + x402 v2 body with `accepts[]` and a base64 `PAYMENT-REQUIRED` header |
| Pay | Sign one `accepts[]` entry, retry with header `PAYMENT-SIGNATURE`; the 200 carries `PAYMENT-RESPONSE` with the settlement transaction |

Settlement runs through Circle Gateway. Unpaid calls are never billed; failed or empty scans are refunded. A plain `GET` on a paid path returns the same 402 challenge, so agents and directories can read the price without paying.

## Data and privacy
AdRadar only reads ads that Meta and Google publish in their public ad libraries. Privacy policy: https://adradarmcp.cloud/en/privacy
