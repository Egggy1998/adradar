# AdRadar for Hermes: Meta Ads Radar MCP

Search the Meta Ad Library from Hermes. Ask which Facebook and Instagram ads a niche or a competitor keeps running, and get each ad scored and explained. AdRadar is not affiliated with Meta Platforms.

This package is configuration only (`plugin.json` + `mcp.json`). It adds AdRadar's hosted MCP server, `https://adradarmcp.cloud/mcp` (Streamable HTTP), to Hermes. There is no local code.

## Install

```bash
hermes plugins install adradar-mcp
hermes mcp login adradar
```

Without sign-in the tools run on a small anonymous free trial. `hermes mcp login adradar` opens AdRadar's OAuth sign-in (Google account, PKCE, dynamic client registration); on the consent screen, pick which AdRadar API key Hermes may use. Hermes stores and refreshes the token, and no key or secret goes into your config.

## Tools

| Tool | What it does | Cost |
|---|---|---|
| `ad_radar_spy` | Search the public Meta Ad Library by keyword and country. Returns active ads with days running, creative reuse, hook type, angle, CTA strength and a 0-100 Winning Score, each linked to the Ad Library. | 1 credit |
| `ad_radar_google` | List a domain's or advertiser's Google ads (Search, Display, YouTube) from the Google Ads Transparency Center, with first shown, last shown and days running. | 1 credit |
| `ad_radar_evaluate` | Score pasted ad copy on a 10-point checklist: copy_score, hook, angle, strengths and missing elements. No ad library search. | 1 credit |
| `ad_radar_balance` | Show the credits left on the connected key. | Free |

Pricing is $0.05 per credit. Failed or empty scans are refunded automatically. New accounts can claim free trial credits at https://adradarmcp.cloud/en/.

The package marks the server `untrusted` and declares these costs, so Hermes asks before each paid call (Once, Session or Always) and asks again before a chat spends more than 20 credits.

## Example prompts

- "Find the longest-running mushroom coffee ads in the US and group them by angle."
- "Which Facebook ads has gymshark kept running the longest in the UK?"
- "Rate this ad copy and tell me what to fix before I launch it: ..."
- "How many AdRadar credits do I have left?"

## Disclosure

- Hosted-only connector. Every tool call goes to `adradarmcp.cloud`, which reads the public Meta Ad Library and Google Ads Transparency Center at request time. Ad copy you send to `ad_radar_evaluate` is processed by an LLM provider to tag hook and angle.
- All tools are read-only. They never access private ad accounts, create ads or spend ad budget. Paid tools deduct AdRadar credits from the connected key.
- Sign-in uses OAuth; Hermes stores and refreshes the token. The package stores no credentials.
- The tool set is served by the remote server at runtime and is not covered by the pinned commit.
- Privacy policy: https://adradarmcp.cloud/en/privacy · Terms: https://adradarmcp.cloud/en/terms · Support: https://adradarmcp.cloud/en/support
