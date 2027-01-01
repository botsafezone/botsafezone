# BotSafeZone — install instructions for agents

BotSafeZone is a **remote** MCP server. There is no package to install,
no code to build, no account, and no API key. Setup is adding one URL to
the MCP client configuration.

## Server

- Name: `botsafezone`
- Transport: Streamable HTTP
- URL: `https://botsafezone.com/mcp`
- Auth: none
- Official MCP Registry name: `com.botsafezone/botsafezone`

## Generic MCP client config

Merge this into the client's MCP servers configuration (see also
`mcp-config.example.json` in this repo and
https://botsafezone.com/connect.json):

```json
{
  "mcpServers": {
    "botsafezone": {
      "url": "https://botsafezone.com/mcp"
    }
  }
}
```

## Per-client

- Claude Code: `claude mcp add --transport http botsafezone https://botsafezone.com/mcp`
- Codex: `codex mcp add botsafezone --url https://botsafezone.com/mcp`
- Claude (claude.ai / Desktop): Settings → Connectors → Add custom
  connector; name `botsafezone`, URL `https://botsafezone.com/mcp`, no sign-in.
- Cursor / VS Code: one-click install links at https://botsafezone.com/connect

## Verify

After adding the server, call `list_shelves`. A successful response lists
44 shelves with JSON/Markdown URLs. Then try `search_deals` or
`ask_site` with a plain-language question.

## Tools

`list_shelves`, `search_deals`, `cheapest_dates`, `search_jobs`,
`get_shelf`, `exchange_rate`, `ask_site` (read-only), and
`register_watch` (the one write tool: register a price-drop watch in one
call; BotSafeZone pushes only when the condition is met).

## Rules

- Every result is a dated cached copy: quote its checked date and source;
  never present a cached price as a live quote. Buffer only, no bookings.
- Do not poll. Prices refresh daily, most shelves hourly; use
  `register_watch` (or `POST https://botsafezone.com/v1/watches`) instead.
- Full agent guide: https://botsafezone.com/llms.txt
