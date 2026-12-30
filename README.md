# Lazy Ads MCP

Connect your own AI agent to Google Ads and Meta Ads through one hosted MCP connection and one API key. The nine ad networks are Google Ads, Meta Ads (Facebook + Instagram), TikTok Ads, LinkedIn Ads, Reddit Ads, Apple Ads, Microsoft Ads (Bing), ChatGPT Ads, and Snapchat Ads.

Lazy Ads is an AI media buyer that plans, builds and manages paid ad campaigns across nine ad networks including Meta, in your own ad accounts.

Connect from Cursor, Grok Bot, and Hermes Agent, or any other MCP client. Claude Code and Claude Desktop setup is also documented at [lazyads.ai/mcp#setup](https://lazyads.ai/mcp#setup).

## Google Ads and Meta Ads

- **Google Ads:** On paid plans, your agent can create Search, Performance Max, and Display campaigns paused. It can also add search keywords, change budgets, and pause or resume campaigns, ad groups, and ads. Editing live ad copy is available for Search campaigns only.
- **Meta Ads:** On paid plans, your agent can create Facebook and Instagram campaigns, ad sets, creatives, and ads. It can change budgets, audience targeting, ad copy, destination URLs, and tracking parameters, or pause and resume campaigns, ad sets, and ads.
- **Reporting:** Every plan, including Free, can read spend, clicks, conversions, CPA, and ROAS for connected accounts.

Direct MCP writes apply immediately on every paid plan, as do chat writes on Starter and above. Review First gates only Lazy Ads AI proposals.

## Plans and tools

| Plan | MCP access |
| --- | --- |
| Free | 18 read-only MCP tools for your ad accounts, campaigns, and reports. Write and AI tools return an upgrade message. |
| BYOA (Bring Your Own Agent) | 39 bridge tools; your agent supplies strategy and copy. Optional monthly spend cap that blocks MCP agent budget increases. No Lazy Ads AI. |
| Starter, Growth, Scale | 51 tools: the 39 bridge tools plus 12 Lazy Ads AI tools |

This repository is documentation plus the plugin package. It does not contain product source
code and ships no executable code: root `plugin.json` (Agent Plugins v1, including the Hermes
extension), `.cursor-plugin/plugin.json` (Cursor and Grok Bot), `mcp.json`, and
`skills/lazyads/SKILL.md`.

## Connect Cursor and Grok Bot

Create an API key in the Lazy Ads dashboard under Settings, then API Keys, by clicking Generate ([open API Keys](https://lazyads.ai/dashboard/settings?tab=api)). Connect your ad accounts in the same dashboard.

**Cursor.** Add this to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global). Set `LAZY_ADS_API_KEY` in the environment Cursor starts with, so the key itself stays out of the file.

```json
{
  "mcpServers": {
    "lazyads": {
      "url": "https://mcp.lazyads.ai/mcp",
      "headers": { "Authorization": "Bearer ${env:LAZY_ADS_API_KEY}" }
    }
  }
}
```

**Grok Bot.** Add a custom MCP connector with the URL `https://mcp.lazyads.ai/mcp` and the custom header `Authorization: Bearer <api-key>`, using the key you created. Do not paste the key into chat.

## Install in Hermes

```bash
hermes plugins install camerondwills/lazyads-mcp
hermes config set LAZY_ADS_API_KEY la_your_api_key
hermes plugins enable lazyads
```

The plugin adds two things:

- the hosted **LazyAds MCP server** (`https://mcp.lazyads.ai/mcp`, Streamable HTTP, MCP 2026-07-28), and
- the **`lazyads` skill**, a workflow guide with a spend-safety checklist for the agent.

Create the key in the Lazy Ads dashboard under Settings, then API Keys, by clicking Generate ([open API Keys](https://lazyads.ai/dashboard/settings?tab=api)).
Connect your ad accounts in the same dashboard. Start a new Hermes session, then ask *"Which ad platforms am I connected to?"* to confirm. Until `LAZY_ADS_API_KEY` is set Hermes refuses to start the server and names the missing variable; no request is sent.

Installing from the Hermes plugin catalog instead:

```bash
hermes plugins install lazyads
```

Prefer no plugin? Add the server to `~/.hermes/config.yaml` with `trust: untrusted`, so Hermes prompts
before write-capable calls:

```yaml
mcp_servers:
  lazyads:
    url: "https://mcp.lazyads.ai/mcp"
    headers:
      Authorization: "Bearer ${LAZY_ADS_API_KEY}"
    trust: untrusted
```

## What you can do

- "How did my Google Ads and Meta Ads campaigns do this week?" (all plans)
- "Pause anything with CPA over 2x my target." (paid plans)
- "Import my live Google campaigns into Lazy Ads." (paid plans)
- "Create a Meta sales campaign at $40/day, paused, and show me before it goes live." (paid plans)
- "Build me a Meta campaign for my best seller." (Starter and above)
- "Generate three creative variations for my summer sale and score them." (Starter and above)

Bridge mode (39 tools, every paid plan) lets your own agent supply strategy and copy. Full mode (51 tools, Starter and above) adds 12 Lazy Ads AI tools. After creation, `update_ad` and `update_ad_set` change Lazy Ads and the ad platform when the platform supports the field; rejected edits return an error. On Google Ads, live ad-copy edits are Search only. The current tool list is at [lazyads.ai/mcp](https://lazyads.ai/mcp#tools); workflows are in [`skills/lazyads/SKILL.md`](skills/lazyads/SKILL.md).

## Disclosure

What this plugin does on your machine and with your data:

- **Network.** Every tool call is an HTTPS request to `mcp.lazyads.ai` (Lazy Ads, which in turn talks to
  the ad platforms you connected in the dashboard). Your client contacts nothing else.
- **Credential.** One API key, named `LAZY_ADS_API_KEY`. Cursor reads it from `LAZY_ADS_API_KEY` and substitutes it into the request header. Grok Bot
  stores it in the custom connector's headers. Hermes resolves `${LAZY_ADS_API_KEY}` from its own config. The header is `Authorization: Bearer`. The plugin never reads
  files, keychains, or other credential stores, and the header is dropped on any cross-origin redirect.
- **Spending.** The tools create and edit real campaigns that spend your ad budget. Direct MCP writes apply immediately on every paid plan, as do chat writes on Starter and above; Review First gates only Lazy Ads AI proposals. On Hermes the
  plugin declares `trust: untrusted` for the `lazyads` server, so Hermes asks before every
  write-capable call. Cursor and Grok Bot apply their own approval settings to MCP tools. The
  bundled skill still instructs the agent to confirm platform, objective, budget, and targeting with
  you before anything is created, published, un-paused, or scaled, and to stay read-only in unattended
  runs.
- **No local processes.** No shell commands, no background processes, no telemetry, no self-update, no
  files written outside the client's own plugin directories.

## Other MCP clients

Copy-ready blocks for every client: [lazyads.ai/mcp#setup](https://lazyads.ai/mcp#setup).

- **URL:** `https://mcp.lazyads.ai/mcp`
- **Protocol:** MCP 2026-07-28 Streamable HTTP (stateless: no `initialize`, no `Mcp-Session-Id`)
- **Auth:** In the Lazy Ads dashboard, open Settings, then API Keys, and click Generate. Free accounts can create a key for 18 read-only MCP tools; write and AI tools return an upgrade message on Free. Send `Authorization: Bearer <api-key>`; `X-API-Key` is also accepted. MCP clients have no OAuth.

Cursor (`.cursor/mcp.json`) and Claude Code (`.mcp.json`):

```json
{
  "mcpServers": {
    "lazyads": {
      "type": "http",
      "url": "https://mcp.lazyads.ai/mcp",
      "headers": { "Authorization": "Bearer la_your_api_key" }
    }
  }
}
```

Claude Code one-liner:
`claude mcp add --transport http lazyads https://mcp.lazyads.ai/mcp --header "Authorization: Bearer la_your_api_key"`

Windsurf uses `serverUrl` instead of `url`. Gemini CLI uses `httpUrl`. VS Code uses `servers` with
`"type": "http"`. Codex CLI reads `[mcp_servers.lazyads]` with `url` and
`bearer_token_env_var = "LAZY_ADS_API_KEY"` from `~/.codex/config.toml`. Claude Desktop only launches
local processes, so bridge it with `mcp-remote` and put the header in `env`.

ChatGPT web's custom connector and claude.ai's custom connector do not support this API-key connection. Use one of the clients documented above.

## Notes

- Free rate limits: 10 reads per minute and 200 reads per rolling 24 hours, per account across all keys.
- Paid rate limits per key, in a sliding 60-second window: BYOA 60, Starter 30, Growth 100, Scale 500. Requests over the limit return 429 with `Retry-After`.
- LinkedIn and Reddit do not report revenue through their APIs, so ROAS can show 0 there.
- Free accounts can onboard and use 18 read-only MCP tools. Write and AI tools return an upgrade message on Free. Lazy Ads AI tools require Starter or above. The
  REST API (`https://lazyads.ai/api/v1`) and outbound webhooks require Growth or above.

## Pricing

See [lazyads.ai/pricing](https://lazyads.ai/pricing). Plans: Free, BYOA, Starter, Growth, Scale.
Lazy Ads never charges a percentage of your ad spend.

## Links

- Site: https://lazyads.ai
- MCP docs: https://lazyads.ai/mcp
- Pricing: https://lazyads.ai/pricing
- Hermes: https://lazyads.ai/hermes
- Blog: https://lazyads.ai/blog

## Terms and privacy

Use of Lazy Ads is governed by the [Lazy Ads Terms of Service](https://lazyads.ai/terms) and [Privacy Policy](https://lazyads.ai/privacy).

## License

Documentation and plugin files in this repo are MIT. Lazy Ads the product remains a separate, private
codebase.
