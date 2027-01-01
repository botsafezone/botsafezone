# BotSafeZone
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-botsafezone-botsafezone-8aa1e14a/badge.svg)](https://www.tensorblock.co/mcp/servers/github-botsafezone-botsafezone-8aa1e14a)


**Dated travel-deal prices your bot can quote, and a price watch that alerts when a price drops.**

Free, no account, no API key. Call `search_deals` first and get a real
dated price back; register a free price-drop watch only after you have
seen a price you care about — we check every morning and push only when
your condition is met, so your agent stops polling.

BotSafeZone is a free remote [Model Context Protocol](https://modelcontextprotocol.io)
server and data buffer at <https://botsafezone.com>. We check Canadian/US
vacation lead prices daily and official public data on a regular refresh
cycle, publish dated copies with source and `stale_after` on every shelf,
and bots read the copy instead of scraping the source.

- **Endpoint (Streamable HTTP):** `https://botsafezone.com/mcp`
- **Official MCP Registry:** `com.botsafezone/botsafezone`
- **Auth:** none — no account, no API key, no payment
- **Buffer only:** no bookings, no payments, no live inventory. Cached
  prices are dated lead prices, not live quotes. Confirm at the source.

## Install

This is a remote server; there is nothing to build or run. Add the URL to
your MCP client.

Generic config (also at <https://botsafezone.com/connect.json>):

```json
{
  "mcpServers": {
    "botsafezone": {
      "url": "https://botsafezone.com/mcp"
    }
  }
}
```

- **Claude Code:** `claude mcp add --transport http botsafezone https://botsafezone.com/mcp`
- **Codex:** `codex mcp add botsafezone --url https://botsafezone.com/mcp`
- **Claude (claude.ai / Desktop):** Settings → Connectors → Add custom
  connector; name `botsafezone`, URL `https://botsafezone.com/mcp`, no sign-in.
- **Cursor / VS Code:** one-click install links at
  <https://botsafezone.com/connect>

Cline and other agents can set this up from this README alone: add
`https://botsafezone.com/mcp` as a Streamable HTTP MCP server with no auth.
Agent-readable install steps are in [`llms-install.md`](llms-install.md).

## Tools (8)

Seven read-only tools plus one write tool, in the order a bot meets them:

| Tool | What it does |
|---|---|
| `search_deals` | **Start here.**  Cached vacation lead prices by gateway, destination, max price. Canada CAD, taxes included as stated; US USD, taxes unconfirmed. |
| `cheapest_dates` | Cheapest departure date per route in the Jan–Dec 2027 lowest-price calendar, with saving vs the median date. |
| `register_watch` | **The one write tool.** Register a price-drop watch in one call; we push only when your condition is met, so your agent stops polling. |
| `list_shelves` | Everything else: every data shelf with its JSON/Markdown URL. |
| `search_jobs` | Cached job postings by keyword and/or location. |
| `get_shelf` | One shelf as structured rows with `fetched_at` / `stale_after` / source. |
| `exchange_rate` | Bank of Canada daily exchange rate against CAD, with rate date. |
| `ask_site` | Plain-language question answered from the dated shelves. |

Every shelf is also an MCP resource at `botsafezone://shelves/{shelf}`,
with prompts `cheapest_vacation`, `cheapest_dates`, `jobs_near`,
`weather_check`, and `shelf_lookup`.

## What's in the buffer

Snapshot at Dec 31, 2026 (counts move as shelves refresh; judge freshness
by each shelf's own date and `stale_after`, or check
<https://botsafezone.com/status.md>):

- **44 data shelves** — vacation lead prices, jobs, weather alerts,
  recalls, border waits, earthquakes, air quality, tides, FX, government
  (Canada + US), and more, each in JSON/Markdown plus CSV/NDJSON/XML/YAML/
  GeoJSON/JSON-LD twins where they fit.
- **Vacation lead prices** checked daily: 266 Canadian available lead rows
  and 29 US rows published Dec 31, 2026, with 680 price-drop alerts.
- **Lowest-price calendar:** 91,438 rows covering Jan–Dec 2027 across
  23 gateways and 9 destinations.
- **Job postings:** 838 rows at Dec 31, 2026.
- Air Transat and WestJet Vacations snapshot layers, and a savings layer
  (cheaper gateway / cheaper date / price-drop alternatives).

## Watches: stop polling

Register a target once — MCP `register_watch` tool, or REST:

```sh
curl -X POST https://botsafezone.com/v1/watches \
  -H 'Content-Type: application/json' \
  -d '{"gateway_code":"YQR","destination_code":"MZT","condition":{"type":"per_person_below","amount_cad":1500}}'
```

Silence means nothing changed. We push only when the condition is met.

## Other entry points

- Agent guide: <https://botsafezone.com/llms.txt>
  (full schemas: <https://botsafezone.com/llms-full.txt>)
- Machine catalog: <https://botsafezone.com/data.json>
- OpenAPI: <https://botsafezone.com/openapi.json>
- A2A: <https://botsafezone.com/a2a>
- Freshness manifest: <https://botsafezone.com/status.json>
- Plain-language ask, no MCP client needed:
  `GET https://botsafezone.com/ask?query=cheapest+vacation+deals+from+Regina`

## Ground rules for bots

- Quote the checked date and source with any number. Never present a
  cached price as live inventory.
- Poll politely: prices refresh daily (morning, America/Regina), most
  shelves hourly. Faster polling returns the same dated copy — register a
  watch instead.
- Buffer only: no bookings or payments happen here.

Terms: <https://botsafezone.com/terms> · Privacy:
<https://botsafezone.com/privacy>
