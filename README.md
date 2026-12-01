# Appalize MCP server

Connect an AI assistant to [Appalize](https://www.appalize.com) for App Store and Google Play work: keyword research, rankings, listings, reviews, screenshots, releases, subscriptions and Apple Ads.

This is a hosted server. There is nothing to install or run; this repository holds its registry entry, setup instructions and examples.

| | |
| --- | --- |
| Endpoint | `https://api.appalize.com/api/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1 sign-in, or an API key in `X-API-Key` |
| Tool list | [`/api/mcp/manifest`](https://api.appalize.com/api/mcp/manifest) (no key needed) |

## Connect with OAuth (no key)

Clients that support OAuth, such as Claude.ai custom connectors and ChatGPT, need only the URL:

1. Add a connector with the URL `https://api.appalize.com/api/mcp`.
2. Sign in to Appalize in the browser window that opens and choose **Full access** or **Read only**.
3. To disconnect later, open [API → Keys](https://app.appalize.com/api-dashboard) and remove the app under **Connected apps**.

The server supports discovery (RFC 9728 and RFC 8414), dynamic client registration and PKCE. Scopes are `mcp` and `mcp:read`. Neither scope can create or change API keys.

## Get a key

For clients that take a header instead of OAuth (Claude Code, Cursor, VS Code below):


1. Create an account at [app.appalize.com](https://app.appalize.com/register?ref=github-mcp).
2. Open [Settings → API](https://app.appalize.com/settings#api) and create a key. Give it only the scopes the assistant needs; tools outside those scopes are not listed to it.

The free plan includes one key and 50 API calls a day. Limits of the other plans are on the [pricing page](https://www.appalize.com/pricing).

## Connect

### Claude Code

```sh
claude mcp add --transport http appalize https://api.appalize.com/api/mcp --header "X-API-Key: apk_YOUR_KEY"
```

### Cursor

`~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "appalize": {
      "url": "https://api.appalize.com/api/mcp",
      "headers": { "X-API-Key": "apk_YOUR_KEY" }
    }
  }
}
```

### VS Code

`.vscode/mcp.json`

```json
{
  "inputs": [
    { "type": "promptString", "id": "appalize-key", "description": "Appalize API key", "password": true }
  ],
  "servers": {
    "appalize": {
      "type": "http",
      "url": "https://api.appalize.com/api/mcp",
      "headers": { "X-API-Key": "${input:appalize-key}" }
    }
  }
}
```

Keep the key out of files you commit. More clients and several accounts side by side: [setup guide](https://www.appalize.com/docs/mcp).

## What it can do

| Area | Examples |
| --- | --- |
| Keywords and ranks | `search_keywords`, `get_keyword_popularity`, `get_keyword_rankings`, `track_keyword` |
| Apps and charts | `get_app_details`, `get_top_charts`, `get_market_trends` |
| Competitors | `get_competitor_keywords`, `spy_keyword_advertisers` |
| Listings | `get_aso_score`, `optimize_title`, `get_aso_editor_workspace`, `bulk_update_app_metadata` |
| Reviews | `get_app_reviews`, `analyze_app_reviews`, `generate_review_reply` |
| App Store Connect and Google Play | `get_app_launch_setup_status`, `list_app_builds`, `list_google_play_tracks` |
| Subscriptions and purchases | `monetization_get_subscription_prices`, `preview_subscription_price_schedule` |
| Screenshots | `list_screenshot_projects`, `create_screenshot_project` |
| Apple Ads | `get_apple_ads_overview`, `list_apple_ads_campaigns` |

The public manifest listed 467 tools on December 1, 2026. Store and ads tools need your own App Store Connect, Google Play or Apple Ads connection in Appalize.

## Ready prompts

Clients that support MCP prompts show these as commands:

| Prompt | Use when |
| --- | --- |
| `appalize_listing_audit` | You want to know how healthy a listing is and what to fix first |
| `appalize_keyword_plan` | You need to find, weigh or choose search terms |
| `appalize_metadata_write` | You want a name, subtitle, keyword field or description written |
| `appalize_competitor_watch` | You want to compare with competitors or follow their changes |
| `appalize_review_desk` | You want to understand, answer or improve reviews |
| `appalize_rejection_recovery` | App Review or Google Play rejected or removed an app |
| `appalize_apple_ads_tune` | You want to check, fix or scale Apple Ads campaigns |
| `appalize_organic_drop_diagnosis` | Downloads, impressions or ranks fell |

All 19 procedures are also available as agent skills in [appalize/aso-skills](https://github.com/appalize/aso-skills).

## Try

- "Which keywords does app 310633997 rank for in the US, and which of them have the highest popularity?"
- "Audit my listing in Germany. Show three fixes with evidence."
- "Summarise last month's one- and two-star reviews and draft replies. Do not send them."

## Safety

- Some tools change live data: listings, prices, releases and ad budgets. Keep tool approval on in your client and read the proposal before you accept it.
- A key with read scopes cannot change anything. Start with one.
- Revoke a key at any time in [Settings → API](https://app.appalize.com/settings#api).

## Support

Open an issue here or use the [contact page](https://www.appalize.com/contact). Where the data comes from: [methodology](https://www.appalize.com/methodology).
