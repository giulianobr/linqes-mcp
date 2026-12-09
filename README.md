# Linq.es Official MCP Server (`https://linq.es/mcp`)

[![mcptry](https://mcptry.com/badge/io.github.giulianobr/linqes-mcp)](https://mcptry.com/servers/io.github.giulianobr/linqes-mcp)
[![Linq.es MCP connector](https://glama.ai/mcp/connectors/io.github.giulianobr/linqes-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.giulianobr/linqes-mcp)

Official Model Context Protocol (MCP) server manifests, IDE plugins, and agent skills for **[Linq.es](https://linq.es)** - the server-rendered Link-in-Bio, `/s/` URL shortener, QR code, vCard, and lead capture platform.

- **Remote MCP Endpoint:** `https://linq.es/mcp` (`streamable-http`, JSON-RPC 2.0, `protocolVersion: "2025-03-26"`)
- **Documentation:** [https://linq.es/integrations/mcp](https://linq.es/integrations/mcp)
- **Authentication:** Personal API Key (`Bearer lnq_live_...`) generated in Linq.es Account Settings (`/admin/account-settings/:profile`)

No local Node.js runtime, Python environment, or Docker container is required. Connect any MCP-compatible client directly over HTTPS.

---

## Quickstart Configuration

### Claude Code CLI
```bash
claude mcp add --transport http linqes https://linq.es/mcp \
  --header "Authorization: Bearer ${LINQES_API_KEY}"
```

### Claude Desktop / `.mcp.json`
```json
{
  "mcpServers": {
    "linqes": {
      "type": "http",
      "url": "https://linq.es/mcp",
      "headers": {
        "Authorization": "Bearer ${LINQES_API_KEY}"
      }
    }
  }
}
```

### Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "linqes": {
      "url": "https://linq.es/mcp",
      "headers": {
        "Authorization": "Bearer lnq_live_YOUR_PERSONAL_API_KEY"
      }
    }
  }
}
```

### Gemini CLI (`~/.gemini/settings.json`)
```json
{
  "mcpServers": {
    "linqes": {
      "httpUrl": "https://linq.es/mcp",
      "headers": {
        "Authorization": "Bearer $LINQES_API_KEY"
      }
    }
  }
}
```

### OpenAI Codex CLI (`~/.codex/config.toml`)
```toml
[mcp_servers.linqes]
url = "https://linq.es/mcp"
bearer_token_env_var = "LINQES_API_KEY"
```

---

## Available MCP Tools (22 Tools)

| Tool | Description |
|---|---|
| `list_profiles` | List all Link-in-Bio profiles owned by the authenticated account (`profileName`, `publicUrl`, `theme`, `vertical`, `font`, `language`, `hideVCard`, `leadCaptureEnabled`, `qrPosterTheme`, `viewCount`). |
| `get_profile_analytics` | Retrieve 7-to-90-day views, link clicks, CTR, top referrers, countries, devices, and daily time series. |
| `list_profile_links` | List every link card and social icon on a profile, including click counts, schedules, and device URLs. |
| `add_profile_link` | Add a new link card, social icon, Author Book Card/Shelf, or Realtor Property Card with optional badges, iOS/Android routing, countdowns, and RFC3339 schedules. |
| `update_profile_link` | Update an existing profile link (title, URL, description, section, Book/Property Card fields, active state, schedules, or routing rules) while preserving untouched fields and purging edge cache. |
| `delete_profile_link` | Delete a link by key and immediately invalidate cached public profile HTML. |
| `import_bio_links` | Import public links from an existing Linktree, Beacons, or external bio URL into a Linq.es profile. |
| `list_shortlinks` | List `/s/:code` branded shortlinks, click totals, device overrides, and GA4 UTM parameters. |
| `create_shortlink` | Create a `/s/:code` shortlink with custom vanity slug, iOS/Android redirects, and GA4 UTM tags. |
| `update_shortlink` | Update an existing `/s/:code` shortlink's destination URL, device redirects, active state, profile association, or GA4 UTM tags. |
| `delete_shortlink` | Permanently delete an owned `/s/:code` shortlink by code. |
| `list_leads` | Retrieve recent contacts (Name, Email, WhatsApp/Phone, timestamp) captured through inline Lead Magnet forms. |
| `create_profile` | Create a new Link-in-Bio profile (3-30 char handle, vertical, theme, font, language; respects Pro 5-profile quota). |
| `delete_profile` | Soft-delete an owned profile into the 30-day Trash Bin (reversible via `restore_profile`). |
| `list_deleted_profiles` | List profiles currently in the account's 30-day Trash Bin with their restore IDs. |
| `restore_profile` | Perform a 1-click lossless restore of a soft-deleted profile from the 30-day Trash Bin. |
| `create_section` | Create a new section header inside a profile (respects Pro 20-section quota). |
| `list_sections` | List all sections and their `sectionId` values for an owned profile. |
| `delete_section` | Delete a section from an owned profile by `sectionId`. |
| `update_profile_appearance` | Update theme, font, header layout, button variant/shape/shadow/hover, `hideBranding`, `hideVCard`, `vertical`, and downloadable QR Poster settings. |
| `update_profile_details` | Update profile name, headline, secondary description/icon, vCard contact info, language, Explore listing, SEO metadata, Lead Capture / VIP List config, and Pixels. |
| `lookup_book` | Look up book metadata and cover art by ISBN-10/13 or title via BrasilAPI/CBL, Google Books, and Open Library. |

Full tool schemas and workflows are documented in [`skills/linqes-mcp/SKILL.md`](skills/linqes-mcp/SKILL.md) and at [https://linq.es/integrations/mcp](https://linq.es/integrations/mcp).

---

## Repository Manifests

```text
linqes-mcp/
├── .claude-plugin/
│   └── plugin.json          # Claude Code Plugin Directory manifest
├── .cursor-plugin/
│   └── plugin.json          # Cursor Marketplace plugin manifest
├── .mcp.json                # Shared Streamable HTTP MCP config (${LINQES_API_KEY})
├── gemini-extension.json    # Gemini CLI Extensions gallery manifest
├── glama.json               # Glama maintainer verification & awesome-mcp-servers CI
├── server.json              # Official MCP Registry manifest (io.github.giulianobr/linqes-mcp)
├── skills/
│   └── linqes-mcp/
│       └── SKILL.md         # Agent skill covering lnq_live_ auth + all 22 MCP tools
├── LICENSE                  # MIT License
└── README.md                # Setup & registry reference
```

### Publishing / Updating the Official MCP Registry

```bash
brew install mcp-publisher
mcp-publisher login github
mcp-publisher publish
```

## Support & Contact

- **Website:** [https://linq.es](https://linq.es)
- **MCP Documentation:** [https://linq.es/integrations/mcp](https://linq.es/integrations/mcp)
- **Help Center:** [https://linq.es/help](https://linq.es/help)
- **Contact:** `hello@linq.es`
