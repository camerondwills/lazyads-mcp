# Lazy Ads MCP

![Lazy Ads](assets/banner.png)

Public listing for the [Lazy Ads](https://lazyads.ai) MCP server. The same package
loads in Cursor, Grok Bot, and [Hermes Agent](https://hermes-agent.nousresearch.com),
and in any other client that speaks [Agent Plugins v1](https://agent-plugins.org/specification) or MCP.

Connect Cursor, Grok Bot, Hermes, Claude, and any MCP-compatible client to your ad accounts across Meta
(Facebook + Instagram), Google, TikTok, LinkedIn, Reddit, Apple, Bing, ChatGPT and Snapchat, through one
hosted MCP connection and one API key.

This repository is documentation plus the plugin package. It does not contain product source
code and ships no executable code: root `plugin.json` (Agent Plugins v1, including the Hermes
extension), `.cursor-plugin/plugin.json` (Cursor and Grok Bot), `mcp.json`, and
`skills/lazyads/SKILL.md`.

## Install in Cursor and Grok Bot

Create an API key in the Lazy Ads dashboard: [the API keys page in your Lazy Ads dashboard](https://lazyads.ai/dashboard/settings?tab=api)
(any paid plan: **BYOA** for the bridge, **Starter and above** for the full suite with Lazy Ads
AI). Connect your ad accounts in the same dashboard. The plugin declares `LAZY_ADS_API_KEY` as a
secret and sends `Authorization: Bearer ${LAZY_ADS_API_KEY}` to `https://mcp.lazyads.ai/mcp`.
The value stays in the client. This repository does not contain it.

**Cursor.** Add Lazy Ads from the plugin marketplace. Set `LAZY_ADS_API_KEY` when Cursor
asks for plugin variables, or later under Configure in Cursor's Plugins settings. To try
this repo before it is listed, copy it to `~/.cursor/plugins/local/lazyads` and reload Cursor.

**Grok Bot.** Add Lazy Ads from the plugin marketplace. When Grok Bot asks for the API key,
enter it in the secure secret card. Do not paste the key into chat. On a Team Bot, add a
secret named `LAZY_ADS_API_KEY`.

A manual MCP entry, without the plugin, is in [Other MCP clients](#other-mcp-clients) below. The
`la_your_api_key` string in those examples is a placeholder, not a key.

## Install in Hermes

```bash
hermes plugins install lazyads
hermes config set LAZY_ADS_API_KEY la_your_api_key
hermes plugins enable lazyads
```

The plugin adds two things:

- the hosted **LazyAds MCP server** (`https://mcp.lazyads.ai/mcp`, Streamable HTTP, MCP 2026-07-28), and
- the **`lazyads` skill**, a workflow guide with a spend-safety checklist for the agent.

Create the key at [the API keys page in your Lazy Ads dashboard](https://lazyads.ai/dashboard/settings?tab=api)
(any paid plan: **BYOA** for the bridge, **Starter and above** for the full suite with Lazy Ads
AI), and connect your ad accounts in the same dashboard. Start a new Hermes session, then ask *"Which ad
platforms am I connected to?"* to confirm. Until `LAZY_ADS_API_KEY` is set Hermes refuses to start the server and
names the missing variable; no request is sent.

Installing straight from this repository, without the catalog:

```bash
hermes plugins install camerondwills/lazyads-mcp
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

- "How did my campaigns do this week?"
- "Pause anything with CPA over 2x my target."
- "Import my live Google campaigns into Lazy Ads with tracking on."
- "Create a Meta sales campaign at $40/day, paused, and show me before it goes live."
- "Build me a Meta campaign for my best seller." (Starter and above)
- "Generate three creative variations for my summer sale and score them." (Starter and above)
- "What ads is a competitor running right now?" (Starter and above)

Bridge mode (39 tools, every paid plan) lets your own agent supply strategy and copy. Full mode (53 tools,
Starter and above) adds 14 Lazy Ads AI tools. Post-create edits (`update_ad`, `update_ad_set`) write Lazy
Ads and the live platform when supported, and fail instead of a silent database-only write. The live
catalog is at [lazyads.ai/mcp](https://lazyads.ai/mcp#tools); workflows are in
[`skills/lazyads/SKILL.md`](skills/lazyads/SKILL.md).

## Disclosure

What this plugin does on your machine and with your data:

- **Network.** Every tool call is an HTTPS request to `mcp.lazyads.ai` (Lazy Ads, which in turn talks to
  the ad platforms you connected in the dashboard). Nothing else is contacted.
- **Credential.** One API key, named `LAZY_ADS_API_KEY`. Cursor and Grok Bot take it as a plugin
  secret and substitute `${LAZY_ADS_API_KEY}` into the request header. Hermes resolves the same
  placeholder from its own config. The header is `Authorization: Bearer`. The plugin never reads
  files, keychains, or other credential stores, and the header is dropped on any cross-origin redirect.
- **Spending.** The tools create and edit real campaigns that spend your ad budget. On Hermes the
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
- **Auth:** API key from the API keys page in your Lazy Ads dashboard (any paid plan); `X-API-Key` is also accepted

Cursor (`.cursor/mcp.json`) and Claude Code (`.mcp.json`):

```json
{
  "mcpServers": {
    "lazyads": {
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

[`skills/lazyads/SKILL.md`](skills/lazyads/SKILL.md) is the skill skills.sh installs from this repository:

```bash
npx skills add camerondwills/lazyads-mcp
```

## Notes

- Per-key rate limits (one-minute window): BYOA 60, Starter 30, Growth 100, Scale 500, Enterprise 1000.
  Bursts return 429 with `Retry-After`.
- LinkedIn and Reddit do not report revenue through their APIs, so ROAS can show 0 there.
- Free accounts can onboard and browse competitor ads. Lazy Ads AI tools require Starter or above. The
  REST API (`https://lazyads.ai/api/v1`) and outbound webhooks require Growth or above.

## Pricing

See [lazyads.ai/pricing](https://lazyads.ai/pricing). Plans: BYOA, Starter, Growth, Scale, Enterprise.
Fixed monthly fee, bring your own ad accounts, not a cut of ad spend.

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
