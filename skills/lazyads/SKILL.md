---
name: lazyads
description: Manage ad campaigns on Meta, Google, TikTok, LinkedIn, Reddit, Apple, Bing, ChatGPT and Snapchat Ads through the hosted LazyAds MCP server. Create, import, edit, pause, sync and report on campaigns; Free accounts get read-only access. Starter and above add Lazy Ads AI builds, creatives and optimisation. Use when the user asks about their ads, campaigns, spend, ROAS, audiences or conversion events.
license: MIT
compatibility: Needs a LazyAds account with an API key in LAZY_ADS_API_KEY and ad accounts connected in the Lazy Ads dashboard. Network access to https://mcp.lazyads.ai.
---

# LazyAds

## What LazyAds Does
LazyAds is an ad management platform. A single MCP connection and one API key reach every
platform you have connected in the Lazy Ads dashboard: Meta (Facebook/Instagram), Google Ads,
TikTok, LinkedIn, Reddit, Apple Ads, Bing Ads, ChatGPT Ads, and Snapchat Ads. There is no need to
wire each ad network separately.

Endpoint: `https://mcp.lazyads.ai/mcp` (Streamable HTTP, MCP 2026-07-28, stateless: no session
handshake). The plugin sends `Authorization: Bearer ${LAZY_ADS_API_KEY}` on every request.
Paid per-key rate limits (1-minute window): BYOA 60, Starter 30, Growth 100, Scale 500.
Exceeding these returns 429 with `Retry-After`.
Free rate limits are per account, shared by all of its keys: 10 reads per minute and 200 reads per rolling 24 hours. Exceeding them returns a tool error.

Three access modes:
- **Free**: 18 read-only tools, listed below. Write and AI tools return an upgrade message and make no changes.
- **Bridge (BYOA + every paid plan)**: 39 tools. Your agent supplies strategy and copy; LazyAds is the connector to ad accounts and syncs stats to the dashboard. Never spends Lazy Ads AI credits.
- **Full MCP (Starter / Growth / Scale)**: the 39 bridge tools plus 12 Lazy Ads AI tools (51 tools). These cover campaign build, chat, creative generation, optimisation, automation, saved competitor analysis and activity log.

The live catalog with descriptions is at https://lazyads.ai/mcp#tools.

## Spend safety (read first)
These tools create and edit real campaigns on real ad accounts, and a launched campaign spends the
user's ad budget. On Hermes, the plugin declares `trust: untrusted` for the `lazyads` server, so
Hermes asks before every write-capable call. Cursor and Grok Bot apply their own approval settings to
MCP tools. This checklist still applies on every client:
- Before any tool that creates, publishes, un-pauses, or raises the budget of a campaign, ad set,
  or ad, state the platform, objective, daily budget and targeting, and wait for the user's
  explicit yes. Do not infer consent from an earlier, broader request.
- Run `check_platform_billing` before the first launch on an account.
- Prefer creating in a paused state when the tool allows it, and tell the user it is paused.
- Pausing, reading and syncing are safe to do without asking. Free accounts can only read; pausing and syncing require a paid plan.
- Under cron or any unattended run, read and report only; never launch or raise spend.

## Setup
This skill ships with the `lazyads` plugin, which already declares the MCP server
(`https://mcp.lazyads.ai/mcp`). Only the API key is needed:
1. Sign up at https://lazyads.ai/pricing (Free for 18 read-only tools, BYOA for bridge-only, or Starter+ for full MCP).
2. Connect your ad platform accounts in the Lazy Ads dashboard (on paid plans, ChatGPT Ads can also be connected with `connect_chatgpt_ads` using an Ads Manager API key; every other platform uses dashboard OAuth or BYO-key cards).
3. Create an API key under Settings, then API Keys, by clicking Generate (https://lazyads.ai/dashboard/settings?tab=api). Free accounts can create a key too.
4. Connect the client with the key. Do not paste the key into chat or into a committed file.
   - Cursor: add `https://mcp.lazyads.ai/mcp` to `.cursor/mcp.json` or `~/.cursor/mcp.json` with header `Authorization: Bearer ${env:LAZY_ADS_API_KEY}`, and set `LAZY_ADS_API_KEY` in Cursor's environment.
   - Grok Bot: add a custom MCP connector with URL `https://mcp.lazyads.ai/mcp` and custom header `Authorization: Bearer <api-key>`.
   - Hermes: `hermes config set LAZY_ADS_API_KEY la_your_api_key` (or add `LAZY_ADS_API_KEY=la_your_api_key` to `~/.hermes/.env`), then `hermes plugins enable lazyads` and start a new session.
5. Confirm with "Which ad platforms am I connected to?" (`list_platform_connections`).

Not using the plugin? Add the server by hand. On Hermes, put this in `~/.hermes/config.yaml` with
`trust: untrusted`, so Hermes asks before write-capable calls:
```yaml
mcp_servers:
  lazyads:
    url: "https://mcp.lazyads.ai/mcp"
    headers:
      Authorization: "Bearer ${LAZY_ADS_API_KEY}"
    trust: untrusted
```

On Cursor or Grok Bot, use the manual connection steps in Setup above. Do not commit the key.

## When to Use This Skill
Load when the user asks about:
- Their ad campaigns (performance, status, spend, ROAS, breakdowns)
- Creating, importing, pausing, scaling, or building campaigns
- Syncing live platform metrics into the Lazy Ads dashboard
- Ad-set level controls: budgets, bids, targeting, keywords, name, end date
- Post-create live ad edits (`update_ad`): copy, destination URL, Meta url_tags (fails instead of a silent DB-only write)
- Ad creative (browse on all plans; attach on paid plans; generate/score on full MCP)
- Whether an ad account can spend (`check_platform_billing`)

## Free Tools (18 read-only)
- Accounts and campaigns: `list_live_platform_campaigns`, `list_campaigns`, `get_ad_details`, `list_platform_connections`, `check_platform_billing`, `get_recent_notifications`
- Reports: `get_campaign_performance`, `get_ad_spend_summary`, `get_breakdown_data`, `get_best_performing_creative`, `compare_campaigns`
- Creatives, audiences and account signals: `list_creatives`, `list_audiences`, `get_account_signals`, `list_platform_audiences`, `list_conversion_events`
- Activity: `get_ai_activity`, `list_activity`
- On Free, use only these tools. Do not create, import, sync, pause or edit anything, and do not call Lazy Ads AI tools. If the user asks for one of those actions, tell them it needs a paid plan.

## Bridge MCP Tools (BYOA-safe, 39)
### Create and publish
- `create_manual_campaign`: create on Meta/Google/TikTok/LinkedIn/Reddit/Apple/Bing/ChatGPT/Snapchat + Lazy Ads (`aiManaged=false`; LinkedIn = campaign group)
- `create_manual_ad_set`: ad set / ad group with geo, age, gender, interests, keywords, custom audiences
- `create_manual_ad`: ads with copy/creative (Meta needs `create_meta_ad_creative` first; others take `imageUrl`)
- `create_meta_ad_creative`: Meta creative from a public image URL + copy
- `update_manual_campaign`: name/objective/daily budget/end date on Lazy Ads + platform
- `duplicate_campaign`: clone a campaign into a new draft

### Import and sync
- `list_live_platform_campaigns`: list campaigns directly from a connected ad account
- `import_platform_campaign`: link an existing live campaign into Lazy Ads
- `sync_campaign_performance` / `sync_all_campaign_performance`: pull live metrics into the **unified Lazy Ads dashboard** (1 to 90 days)

### Manage live campaigns
- `list_campaigns`: Lazy Ads campaigns with status + latest synced metrics
- `get_ad_details`: full ad set + ad copy + creative details
- `pause_resume_campaign` / `pause_resume_ad_set` / `pause_resume_ad`: propagates to the live platform
- `set_campaign_budget` / `set_ad_set_budget`: daily budgets (ad-set budgets on Meta ABO, TikTok, LinkedIn, Reddit)
- `update_ad_set_targeting`: live audience targeting including Meta Advantage+ / `advantageAudience`. Meta placement pins are preferences, not a hard exclusion
- `update_ad_set_bid`: manual bid on LinkedIn, TikTok, ChatGPT, or Snapchat (null = LinkedIn auto bid)
- `add_ad_set_keywords`: Google / Bing / Apple search keywords with match types
- `update_ad`: live copy (Google Ads Search campaigns only), destination URL, and Meta `url_tags` / UTMs (fails instead of DB-only when the platform cannot apply the change)
- `update_ad_set`: rename an ad set or set its end date (Meta/TikTok end dates)

### Analytics
- `get_campaign_performance` / `get_ad_spend_summary` / `get_breakdown_data` / `get_best_performing_creative` / `compare_campaigns`

### Creatives, audiences, and account
- `list_creatives` (lifetime ROAS/spend + predicted scores) / `attach_creative_to_ad`
- `list_audiences`: audiences currently used across ad sets
- `get_account_signals`: what the AI sees on a connected account: pixels with fire volume, conversion events (7d/30d counts), custom/lookalike/retargeting audiences with sizes, plus the event ladder (optimize-for-now, then graduate-to) and audience plan (exclusions, warm sets, lookalike seed, recommended creates)
- `list_platform_audiences`: audiences on the connected account with kinds/sizes + plan picks; attach ids via `targeting.customAudienceIds` where `capabilities.listAudiences` is true
- `list_conversion_events`: pixel / tag events with 7d/30d counts, funnel stage, recommended optimization event, graduation rule
- `create_audience`: `website_visitors` | `website_event` | `purchasers` | `leads` | `engagement` | `lookalike` on Meta / TikTok / Snapchat / Google; returns the existing audience instead of duplicating
- `update_optimization_event`: switch a live Meta ad set to another pixel event / custom conversion (event graduation); low volume or a switch inside the 14-day cooldown come back as `warnings`
- `list_platform_connections` / `connect_chatgpt_ads` / `check_platform_billing`
- `get_recent_notifications`

### BYOA hierarchy workflow
0. `get_account_signals` (which event has volume, which audiences to exclude / retarget / seed; `create_audience` for anything missing)
1. `create_manual_campaign` (platform + objective + budget)
2. `create_manual_ad_set` (targeting / audiences)
3. Meta: `create_meta_ad_creative`, then `create_manual_ad`; others: `create_manual_ad` with `imageUrl`
4. `sync_campaign_performance` so the Lazy Ads dashboard shows spend/ROAS without logging into each ads manager

## Full MCP Tools (Starter+, adds 12)
### Campaign build and automation
- `build_ai_campaign`: trigger a full Lazy Ads AI campaign build. Same options as the dashboard and REST `POST /api/v1/campaigns/build`: `platforms`, `dailyBudgetUsd`, `objectiveOverride`, `creativeMix` (`ai_decide` | `images_only` | `videos_only` | `images_and_videos` | `existing`), `preferredCreativeIds`, `preferredPagePostId`, `socialContentIds`, `referenceCreativeIds`, `customInstructions`, `confirmNotPolitical`.
- `get_campaign_build_status`: poll build progress (2 to 5 minutes)
- `set_campaign_automation`: toggle Tracking (dashboard + analysis) and Management (optimizer may edit) on a campaign

### AI and optimisation
- `get_optimization_suggestions`: AI analysis with action recommendations
- `chat_with_lazy_ads`: ask the Lazy Ads assistant anything about the account (it can act)
- `get_creative_score`: predicted performance before launch
- `generate_creative`: AI image/video generation (credits + quota enforced)
- `get_audience_suggestions`: AI targeting from a description

### Saved competitor analysis
- `list_competitors`: list the competitors tracked in the Lazy Ads dashboard
- `get_competitor_analysis`: read stored analysis for tracked competitors. Omit `competitorName` for all of them.

These two tools only read saved data. Live competitor ad search and scans are not available through MCP.

### Activity (also available on Free)
- `get_ai_activity`: recent Lazy Ads AI tasks
- `list_activity`: searchable user-facing log: credit charges and campaign/ad-set/ad changes

## Example Workflows

### BYOA: Manual Campaign Launch
"Create a Meta campaign named Summer Sale with OUTCOME_SALES objective and $40/day, then sync performance after it has data."
`create_manual_campaign`, then `create_manual_ad_set`, then `create_meta_ad_creative`, then `create_manual_ad`, then later `sync_campaign_performance`

### Import what is already running
"Bring my live Google campaigns into Lazy Ads."
`list_live_platform_campaigns` (platform=google), then `import_platform_campaign` per id, then `sync_all_campaign_performance`

### Pick the right conversion event
"Should my Meta campaign optimize for Purchase or Lead?"
`list_conversion_events` (platform=meta): read `eventPlan.primary` / `graduateTo` and the 7d counts; if Purchase already clears ~50/week, `update_optimization_event` on the ad set with `customEventType: "PURCHASE"`

### Build warm audiences before launch
"Set up retargeting for my Meta account."
`list_platform_audiences` (platform=meta), then `create_audience` for each `plan.recommendedCreates` entry (e.g. `website_visitors` 30d, `purchasers` 180d, `lookalike` from the purchaser seed), then pass ids into `create_manual_ad_set` `targeting.customAudienceIds`

### Morning Campaign Review
"Check my campaigns: anything I should be worried about today?"
`list_campaigns` + `get_campaign_performance` (+ `get_breakdown_data` for the outlier). Available on all plans, including Free.

### Pause Underperformers
"Pause any campaigns where CPA is more than 2× my target for 3+ days"
Identify via performance tools, then `pause_resume_campaign` / `pause_resume_ad_set` / `pause_resume_ad`

### Edit a live ad or ad set
"Rename the Summer Sale ad set and change the headline plus landing URL on the winning ad."
`update_ad_set` (name / end date), then `update_ad` (copy, destination URL, Meta `url_tags`). On Google Ads, live ad-copy edits are Search only. Both fail instead of a silent DB-only write when the platform cannot apply the field.

### Full MCP: AI Campaign Build
"Build me a Meta campaign for my best-selling product with $50/day budget"
`build_ai_campaign` + `get_campaign_build_status` (Starter+ only)

## Pitfalls
- Free accounts are read-only. Importing and syncing are paid-plan actions.
- BYOA cannot call Lazy Ads AI tools (`build_ai_campaign`, `chat_with_lazy_ads`, `generate_creative`, etc.); the server answers with a plan error, not an OpenRouter error
- Bridge create/update requires a connected platform account in the dashboard; run `check_platform_billing` before launching spend
- `update_ad` and `update_ad_set` write the live platform when supported. Published entities fail instead of a silent DB-only write when the API cannot apply the field.
- Campaign builds (full MCP) take 2 to 5 minutes: poll with `get_campaign_build_status`
- Creative generation and AI builds consume monthly AI credits on AI plans
- LinkedIn and Reddit do not report revenue via API; ROAS can show 0 there
- Prefer `sync_all_campaign_performance` over one sync per campaign to stay under the per-minute rate limit
- Do not expect a sticky MCP session: the API key (and any protocol headers your client manages) goes on every call
- The REST API and outbound webhooks are Growth+; BYOA/Starter keys are MCP-only
