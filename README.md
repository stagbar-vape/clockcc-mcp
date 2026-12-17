# ClockCC MCP Server

[![ClockCC MCP connector](https://glama.ai/mcp/connectors/com.clockcc/clockcc/badges/score.svg)](https://glama.ai/mcp/connectors/com.clockcc/clockcc)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-stagbar-vape-clockcc-mcp-feda43aa/badge.svg)](https://www.tensorblock.co/mcp/servers/github-stagbar-vape-clockcc-mcp-feda43aa)


ClockCC is a free, no-key MCP server with 10 read-only tools for world time, time-zone conversion, meeting slots, DST changes, sunrise/sunset, public holidays, and exchange rates — every answer cited to its source page with an as-of timestamp.

- **Endpoint:** `https://clockcc.com/mcp` (Streamable HTTP, stateless JSON-RPC 2.0)
- **Documentation:** https://clockcc.com/mcp-docs
- **Official MCP Registry:** `com.clockcc/clockcc`
- **Authentication:** none — no API key, no account, no sign-up
- **Rate limit:** 60 requests/minute/IP
- **Access:** read-only

## Connect

Most MCP clients that support remote (Streamable HTTP) servers only need the endpoint URL:

```json
{
  "mcpServers": {
    "clockcc": {
      "url": "https://clockcc.com/mcp"
    }
  }
}
```

## Tools

| Tool | What it does |
|---|---|
| `current_time` | Current time in a city or time zone |
| `time_difference` | Time difference between two places |
| `convert_time` | Convert a time between time zones |
| `sun_times` | Sunrise and sunset times |
| `holidays` | Public holidays for a country/year |
| `next_holiday` | The next upcoming public holiday |
| `dst_changes` | Daylight-saving time changes |
| `exchange_rate` | Mid-market reference exchange rates from verified daily snapshots (not bank rates) |
| `flag_facts` | Country flag facts |
| `meeting_slots` | Meeting times that work across time zones |

Every answer carries its source page URL on [clockcc.com](https://clockcc.com) and an as-of timestamp, so results can be checked against the page they came from.

## About this repository

This repository is the public home for the ClockCC MCP server listing: documentation, the registry `server.json`, and the project logo. The server itself is hosted remotely at the endpoint above — there is nothing to install or run locally.

## License

MIT
