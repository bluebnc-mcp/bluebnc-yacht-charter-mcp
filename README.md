# Bluebnc Yachting — Luxury Yacht Charter MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-bluebnc-mcp-bluebnc-yacht-charter-mcp-726cc2b7/badge.svg)](https://www.tensorblock.co/mcp/servers/github-bluebnc-mcp-bluebnc-yacht-charter-mcp-726cc2b7)

Official remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server for **[Bluebnc Yachting](https://www.bluebnc.com)** (`Bluebnc INC`).

Search Bluebnc's live luxury yacht charter fleet across Mallorca, Ibiza & Formentera, the French Riviera & Monaco, Amalfi Coast, Sardinia & Corsica, The Bahamas, St Barth, and the British Virgin Islands — check real-time date availability and indicative pricing, read destination guides, and prepare pre-filled charter enquiries.

## Hosted MCP Endpoint

- **Streamable HTTP URL:** `https://www.bluebnc.com/mcp`
- **Authentication:** None (public, anonymous, read-only)
- **Server Card:** `https://www.bluebnc.com/mcp/server-card`
- **Agent Discovery (`llms.txt`):** `https://www.bluebnc.com/llms.txt`

## Connect in 10 Seconds

### Claude Desktop / Cursor / Windsurf / Generic MCP Client

```json
{
  "mcpServers": {
    "bluebnc-yacht-charter": {
      "url": "https://www.bluebnc.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http bluebnc https://www.bluebnc.com/mcp
```

## Available Tools (9 Read-Only Tools)

| Tool | Description |
| --- | --- |
| `list_charter_destinations` | List luxury yacht charter destinations served by Bluebnc |
| `search_charter_yachts` | Search the live charter fleet by destination, guests, length, and charter type |
| `get_charter_yacht` | Retrieve detailed yacht specifications, crew, amenities, and indicative pricing |
| `check_charter_dates` | Check live date-specific yacht availability and indicative charter totals |
| `get_destination_guide` | Read curated destination guides for Mediterranean and Caribbean cruising grounds |
| `get_company_facts` | Retrieve verified company information for Bluebnc Yachting |
| `prepare_charter_enquiry` | Generate a pre-filled enquiry hand-off link on `bluebnc.com` (collects no PII) |
| `search` | Broad search across Bluebnc yachts and charter destinations |
| `fetch` | Fetch a structured Bluebnc yacht or destination resource |

## Privacy & Safety

All tools are **100% read-only and anonymous** (`readOnlyHint: true`, `destructiveHint: false`). The server never books, holds, charges, sends enquiries automatically, or accepts personal data.

- **Privacy Policy:** https://www.bluebnc.com/en-es/privacy
- **Terms of Service:** https://www.bluebnc.com/en-es/terms
- **Support:** charter@bluebnc.com
