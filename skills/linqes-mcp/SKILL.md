---
name: linqes-mcp
description: Connect to the official Linq.es remote Streamable HTTP MCP server at https://linq.es/mcp (v1.1.0, 22 tools) to manage Link-in-Bio profiles, 30-day Trash Bin recovery, sections, themes & QR Posters, Author Book Cards/Shelf (ISBN lookup), Realtor Property Cards, /s/ branded shortlinks with GA4 UTM parameters, 90-day click analytics, and Lead Capture / VIP Lists. Use when automating profile creation or updates, importing external Linktree or bio pages, building Author or Realtor showcases, generating campaign shortlinks, or querying conversion metrics and leads.
metadata:
  author: Team Linq.es
  version: 1.1.0
  homepage: https://linq.es/integrations/mcp
  endpoint: https://linq.es/mcp
  protocol_version: "2025-03-26"
---

# Linq.es Official MCP Server Skill

Linq.es hosts a remote Model Context Protocol (MCP) server over Streamable HTTP JSON-RPC 2.0 (`protocolVersion: "2025-03-26"`) at `https://linq.es/mcp`. No local Node.js package, Python runtime, or Docker container is required.

## 1. Authentication & Personal API Key Setup

MCP server access requires a Linq.es Pro account and a Personal API Key:

1. Sign in to Linq.es and open **Account Settings** (`/admin/account-settings/:profile`).
2. Generate a **Personal API Key**.
3. Copy the token immediately. Every valid token uses the `lnq_live_` prefix followed by 48 hexadecimal characters (57 characters total, for example `lnq_live_0123456789abcdef0123456789abcdef0123456789abcdef`). Do not use `linq_` as the prefix; the server strictly validates `lnq_live_`.
4. Store the key in your environment as `LINQES_API_KEY` and pass it in the HTTP header:
   ```text
   Authorization: Bearer lnq_live_YOUR_PERSONAL_API_KEY
   ```

Raw keys are shown once at creation time and stored server-side only as SHA-256 hashes. Keys can be rotated or revoked at any time in `/admin/account-settings/:profile`. Never hardcode or commit a live `lnq_live_` key into version control.

## 2. Client Configuration (Claude, Cursor, Codex, Windsurf, Gemini CLI)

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

### OpenAI Codex CLI (`~/.codex/config.toml`)
```toml
[mcp_servers.linqes]
url = "https://linq.es/mcp"
bearer_token_env_var = "LINQES_API_KEY"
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

### Windsurf (`~/.codeium/windsurf/mcp_config.json`)
```json
{
  "mcpServers": {
    "linqes": {
      "serverUrl": "https://linq.es/mcp",
      "headers": {
        "Authorization": "Bearer lnq_live_YOUR_PERSONAL_API_KEY"
      }
    }
  }
}
```

## 3. Connection Verification

Inspect public server discovery metadata (no token required):

```bash
curl -sS https://linq.es/mcp
```

Verify authenticated tool listing over JSON-RPC 2.0:

```bash
curl -sS -X POST https://linq.es/mcp \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${LINQES_API_KEY}" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## 4. Complete Reference: All 22 Linq.es MCP Tools

Always call `list_profiles` first when the user has not specified an exact profile handle (`profile`), since a Pro account can own up to 5 independent profiles.

### 1. `list_profiles`
Lists all Link-in-Bio profiles owned by the authenticated account, returning `profileName`, `name`, `headline`, `theme`, `vertical`, `font`, `language`, `hideVCard`, `leadCaptureEnabled`, `qrPosterTheme`, `listedInExplore`, `publicUrl`, and `viewCount`.
- **Required arguments:** none (`{}`)

### 2. `get_profile_analytics`
Returns aggregated `totalViews`, `totalClicks`, `ctrPercent`, `referrers`, `countries`, `devices`, and daily time-series breakdown (`dailySeries`) for a profile.
- **Required arguments:**
  - `profile` (string): Profile handle (for example `"alex"`).
- **Optional arguments:**
  - `days` (integer): Lookback window in days (default `7`, max `90`).

### 3. `list_profile_links`
Lists every link on a Link-in-Bio profile, including `key`, `title`, `url`, `description`, `active`, `isSocial`, `sectionId`, click count, schedule timestamps, device routing URLs, Book Card/Shelf fields, and Property Card fields.
- **Required arguments:**
  - `profile` (string): Profile handle.

### 4. `add_profile_link`
Creates a new link card, header social icon, Author Book Card/Shelf item, or Realtor Property Card on a profile and purges the edge/profile cache immediately (up to 100 links per profile on Pro).
- **Required arguments:**
  - `profile` (string): Target profile handle.
  - `title` (string): Button display label, book title, or property headline.
  - `url` (string): Default `http://` or `https://` destination URL.
- **Optional arguments:**
  - `description` (string): Short description or book synopsis (max 300 chars).
  - `sectionId` (string): Section ID from `create_section` or `list_sections` to place the link inside a section.
  - `isSocial` (boolean): Set `true` to render as a header social icon.
  - `badgeText` (string): Highlight pill label (for example `"NEW"`).
  - `iosUrl` (string): iOS App Store or deep-link destination override.
  - `androidUrl` (string): Android Google Play or deep-link destination override.
  - `showCountdown` (boolean): Show a live countdown timer when `scheduleStart` is in the future.
  - `showClickBadge` (boolean): Display a public click count badge on the link card.
  - `scheduleStart` (string): Visibility start timestamp in RFC3339 format (for example `"2026-11-20T14:00:00Z"`).
  - `scheduleEnd` (string): Visibility expiration timestamp in RFC3339 format.
  - **Author Book Card / Shelf fields:** `bookCoverUrl` (string, 2:3 cover URL), `bookSubtitle` (string), `bookIsbn` (string, ISBN-10/13 for Schema.org Book JSON-LD), `bookStatus` (`""` | `"launch"` | `"preorder"` | `"kindle_unlimited"` | `"bestseller"` | `"free"` | `"audiobook"`), `bookLayout` (`"card"` | `"shelf"`), `bookAffiliateId` (string, Amazon Associates tag), `bookLinks` (array of up to 6 `{format, label, url}` store buttons).
  - **Realtor Property Card fields:** `propertyPrice` (string, e.g. `"$1,250,000"` or `"R$ 890.000"`), `propertySpecs` (string, e.g. `"3 Beds · 2 Baths · 1,850 sqft"`), `propertyLocation` (string, e.g. `"Coral Gables, FL"`), `propertyStatus` (string, e.g. `"for_sale"`, `"for_rent"`, `"open_house"`, `"new_listing"`, `"sold"`), `propertyImageUrl` (string, listing photo URL).

### 5. `update_profile_link`
Updates an existing profile link by its unique `key` and invalidates the cached public page, while preserving existing `description`, security flags (`isPasswordProtected`, `isSensitive`), `isFeatured`, `sectionId`, `animation`, schedules, Book Card fields, and Property Card fields when omitted. Call `list_profile_links` first to look up the link `key` and current field values.
- **Required arguments:**
  - `key` (string): Unique link identifier from `list_profile_links`.
  - `profile` (string): Owning profile handle.
  - `title` (string): Updated display title.
  - `url` (string): Updated `http://` or `https://` destination URL.
  - `active` (boolean): `true` to keep visible, `false` to hide without deleting.
- **Optional arguments:**
  - `description` (string), `sectionId` (string), `isSocial` (boolean), `badgeText` (string), `iosUrl` (string), `androidUrl` (string), `showCountdown` (boolean), `showClickBadge` (boolean), `isFeatured` (boolean), `animation` (string), `scheduleStart` (string, RFC3339), `scheduleEnd` (string, RFC3339).
  - **Author Book Card / Shelf fields:** `bookCoverUrl`, `bookSubtitle`, `bookIsbn`, `bookStatus`, `bookLayout`, `bookAffiliateId`, `bookLinks`.
  - **Realtor Property Card fields:** `propertyPrice`, `propertySpecs`, `propertyLocation`, `propertyStatus`, `propertyImageUrl`.

### 6. `delete_profile_link`
Permanently deletes a link from a profile by `key` and purges the profile cache. Confirm with the user before deleting active links.
- **Required arguments:**
  - `key` (string): Unique key of the link to remove.

### 7. `import_bio_links`
Fetches a public external bio page (such as Linktree, Beacons, or Bio.link), extracts its public outbound links, adds them to the target Linq.es profile (up to the 100-link Pro profile cap), and refreshes the profile cache.
- **Required arguments:**
  - `profile` (string): Destination Linq.es profile handle.
  - `url` (string): Public source bio URL (for example `"https://linktr.ee/example"`).

### 8. `list_shortlinks`
Lists all `/s/:code` redirect shortlinks owned by the authenticated user (up to 500 active on Pro), returning `totalShortLinks`, `totalClicks`, destination URLs, device overrides, and UTM tags.
- **Optional arguments:**
  - `profile` (string): Filter shortlinks associated with a specific profile handle.

### 9. `create_shortlink`
Creates a new shortlink at `https://linq.es/s/:code` with optional custom vanity slug, device-aware iOS/Android redirects, and GA4 UTM query tags.
- **Required arguments:**
  - `targetUrl` (string): Destination `http://` or `https://` URL.
- **Optional arguments:**
  - `code` (string): Custom vanity slug (`3-50` alphanumeric, hyphen, or underscore characters; omit to auto-generate a 6-character Base62 code). Reserved system routes (`api`, `admin`, `login`, `vs`, `tools`, `mcp`, etc.) are rejected.
  - `title` (string): Internal label for dashboard organization.
  - `profile` (string): Optional owned profile handle association.
  - `iosUrl` (string): Optional iOS redirect override URL.
  - `androidUrl` (string): Optional Android redirect override URL.
  - `utmSource` (string): `utm_source` parameter appended on redirect.
  - `utmMedium` (string): `utm_medium` parameter appended on redirect.
  - `utmCampaign` (string): `utm_campaign` parameter appended on redirect.
  - `utmTerm` (string): `utm_term` parameter appended on redirect.
  - `utmContent` (string): `utm_content` parameter appended on redirect.

### 10. `update_shortlink`
Updates an existing owned `/s/:code` shortlink's destination URL, device redirects, active state, profile association, title, or GA4 UTM tags.
- **Required arguments:**
  - `code` (string): Existing shortlink slug to update.
- **Optional arguments:**
  - `targetUrl` (string), `iosUrl` (string), `androidUrl` (string), `title` (string), `profile` (string, must be owned), `active` (boolean), `utmSource` (string), `utmMedium` (string), `utmCampaign` (string), `utmTerm` (string), `utmContent` (string).

### 11. `delete_shortlink`
Permanently deletes an owned `/s/:code` shortlink by `code`. Confirm with the user before deleting active campaign links.
- **Required arguments:**
  - `code` (string): Shortlink slug to permanently delete.

### 12. `list_leads`
Retrieves contacts (Name, Email, WhatsApp/Phone, timestamp) submitted through a profile's inline Lead Magnet form.
- **Required arguments:**
  - `profile` (string): Profile handle to inspect.
- **Optional arguments:**
  - `limit` (integer): Maximum recent leads to return (default `50`, max `200`).

### 13. `create_profile`
Creates a new Link-in-Bio profile owned by the authenticated Pro user (respects the Pro 5-profile quota).
- **Required arguments:**
  - `profileName` (string): URL handle slug (`3-30` lowercase letters, digits, or hyphens; must not be reserved or taken).
  - `name` (string): Display name shown at the top of the profile page (1-80 chars).
- **Optional arguments:**
  - `headline` (string): Short bio/headline (max 200 chars).
  - `theme` (string): Visual theme ID (e.g. `"default"`, `"black"`, `"white"`, `"vintage-rose"`, `"midnight"`, `"nord"`, `"dracula"`, `"minimalist"`).
  - `font` (string): Typography font (e.g. `"Inter"`, `"Playfair Display"`, `"Lora"`, `"Merriweather"`, `"Outfit"`, `"Space Mono"`).
  - `language` (string): Public page language (`"en"`, `"pt"`, or `"es"`).
  - `vertical` (string): Profile vertical (`""`, `"author"`, `"realtor"`, `"creator"`, or `"general"`).

### 14. `delete_profile`
Soft-deletes an owned profile into the 30-day Trash Bin and purges public caches. The profile and its links can be recovered within 30 days using `restore_profile`.
- **Required arguments:**
  - `profile` (string): Owned profile handle to soft-delete.

### 15. `list_deleted_profiles`
Lists soft-deleted profiles currently held in the authenticated account's 30-day Trash Bin, including each entry's restore `id` and expiration timestamp.
- **Required arguments:** none (`{}`)

### 16. `restore_profile`
Performs a 1-click lossless restore of a soft-deleted profile from the 30-day Trash Bin back to live status and refreshes caches.
- **Required arguments:**
  - `id` (string): Trash Bin entry ID obtained from `list_deleted_profiles`.

### 17. `create_section`
Creates a new section header (such as `"My Book Shelf"` or `"Featured Properties"`) inside an owned profile and returns its `sectionId` (respects the Pro 20-section quota per profile).
- **Required arguments:**
  - `profile` (string): Owned profile handle.
  - `title` (string): Section heading title (1-80 chars).

### 18. `list_sections`
Lists all sections and their `sectionId` values configured on an owned profile.
- **Required arguments:**
  - `profile` (string): Owned profile handle.

### 19. `delete_section`
Deletes a section from an owned profile by `sectionId` and purges the profile cache.
- **Required arguments:**
  - `profile` (string): Owned profile handle.
  - `sectionId` (string): Section ID obtained from `list_sections` or `create_section`.

### 20. `update_profile_appearance`
Updates a profile's visual theme, typography, header layout, button styling, branding/vCard visibility, vertical, and downloadable QR Poster design, then invalidates all cache tiers. Omitted fields preserve their existing values.
- **Required arguments:**
  - `profile` (string): Owned profile handle.
- **Optional arguments:**
  - `theme` (string): Visual theme ID.
  - `font` (string): Font family name.
  - `headerLayout` (string): `"classic"` | `"fullscreen"` | `"portrait"` | `"split"`.
  - `buttonVariant` (string): `"solid"` | `"open"` | `"outline"` | `"glass"`.
  - `buttonShape` (string): `"rounded"` | `"pill"` | `"soft"` | `"sharp"`.
  - `buttonShadow` (string): `"none"` | `"soft"` | `"hard"`.
  - `buttonHover` (string): `"none"` | `"scale"` | `"lift"` | `"glow"`.
  - `hideBranding` (boolean): Hide the `"Create your Linq.es"` footer badge (Pro).
  - `hideVCard` (boolean): Hide the public `"Save Contact (.vcf)"` button and disable vCard downloads.
  - `vertical` (string): `""` | `"author"` | `"realtor"` | `"creator"` | `"general"`.
  - **QR Poster settings:** `qrPosterHeadline` (string, max 40 chars), `qrPosterName` (string, max 40 chars), `qrPosterBadge` (string, max 60 chars), `qrPosterSubtitle` (string, max 80 chars), `qrPosterTheme` (`"gold"` | `"white"` | `"emerald"` | `"royal"` | `"crimson"`).

### 21. `update_profile_details`
Updates a profile's identity, vCard contact info, language, Explore directory visibility, SEO metadata, Lead Capture / VIP List settings, and conversion Pixels, then purges the profile cache. Omitted fields preserve their existing values.
- **Required arguments:**
  - `profile` (string): Owned profile handle.
- **Optional arguments:**
  - **Identity & vCard:** `name` (string), `headline` (string), `secondaryDesc` (string), `secondaryDescIcon` (string), `contactPhone` (string), `contactEmail` (string), `company` (string), `language` (`"en"` | `"pt"` | `"es"`), `listedInExplore` (boolean).
  - **SEO Metadata:** `seoPageTitle` (string), `seoDescription` (string).
  - **Lead Capture / VIP List:** `leadCaptureEnabled` (boolean), `leadCaptureTitle` (string), `leadCaptureDescription` (string), `leadCaptureType` (string), `leadCaptureButtonText` (string), `leadCaptureCampaign` (string), `leadWebhookURL` (string, SSRF-validated webhook URL).
  - **Tracking Pixels:** `metaPixelId` (string), `ga4MeasurementId` (string), `tiktokPixelId` (string).

### 22. `lookup_book`
Looks up book metadata (title, author, ISBN, synopsis, and 2:3 cover image URL) by ISBN-10/13 or book title using BrasilAPI/CBL, Google Books, and Open Library.
- **Required arguments:**
  - `query` (string): ISBN-10, ISBN-13, or book title to search.

## 5. Common Agent Workflows

1. **Campaign Launch (Shortlink + Bio Card):**
   - Call `list_profiles` to confirm the target `profile` handle.
   - Call `create_shortlink` with `targetUrl`, custom `code`, `utmSource: "bio"`, `utmMedium: "profile"`, and `utmCampaign` (or refine an existing slug with `update_shortlink`).
   - Call `add_profile_link` pointing to the destination or shortlink with `badgeText: "NEW"` and optional `scheduleStart` / `scheduleEnd`.
2. **Migration from Linktree or Beacons:**
   - Call `import_bio_links` with the user's existing public bio URL and target `profile`.
   - Call `list_profile_links` to review imported titles and URLs, then refine ordering, descriptions, sections, or badges with `update_profile_link`.
3. **Weekly Attribution & Lead Review:**
   - Call `get_profile_analytics` with `days: 30` and `list_shortlinks` to compare CTR, top referrers, countries, and shortlink clicks.
   - Call `list_leads` with `limit: 50` to summarize recent inbound contacts.
4. **Author Showcase (ISBN Lookup -> Book Card / Book Shelf):**
   - Call `create_profile` (with `vertical: "author"`, `theme: "vintage-rose"` or `"linen"`, and serif `font: "Playfair Display"`) or confirm an existing profile via `list_profiles`.
   - Call `lookup_book` with each book's ISBN-10/13 or title to retrieve verified cover art, ISBN, and synopsis.
   - Call `create_section` (for example `"My Book Shelf"`) to obtain a `sectionId`.
   - Call `add_profile_link` for each book passing `sectionId`, `bookCoverUrl`, `bookIsbn`, `bookSubtitle`, `bookStatus` (e.g. `"launch"` or `"kindle_unlimited"`), `bookLayout: "shelf"` (or `"card"` for a featured release), `bookAffiliateId`, and `bookLinks` (Amazon, Audible, Apple Books, etc.).
   - Optionally call `update_profile_details` to enable a Reader VIP List (`leadCaptureEnabled: true`) and configure SEO metadata.
5. **Realtor Listing Hub (Property Cards + Printable QR Poster):**
   - Call `create_profile` (with `vertical: "realtor"`) or update an existing page with `update_profile_details` to set vCard contact details (`contactPhone`, `contactEmail`, `company`), Lead Capture for buyer inquiries, and tracking pixels.
   - Call `create_section` (for example `"Featured Properties"`) to get a `sectionId`.
   - Call `add_profile_link` for each active listing with `sectionId`, `propertyPrice`, `propertySpecs`, `propertyLocation`, `propertyStatus` (e.g. `"open_house"` or `"for_sale"`), and `propertyImageUrl`.
   - Call `update_profile_appearance` to configure the printable Open House sign (`qrPosterHeadline`, `qrPosterName`, `qrPosterBadge`, `qrPosterSubtitle`, `qrPosterTheme: "gold"` or `"emerald"`).
