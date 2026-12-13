# MemeTape Skills & MCP for Claude Code, Claude Web & Cursor

Generate viral 9:16 AI short-form videos (TikTok, Instagram Reels, YouTube Shorts) from photos directly inside **Claude Web**, **Claude Desktop**, **Claude Code**, and **Cursor** using the official **MemeTape Remote MCP Server** (`https://memetape.com/mcp`).

## Quick Install

### Option 1: Claude Code (Skills + Remote MCP)

```bash
# Add the MemeTape remote MCP server
claude mcp add --transport http memetape https://memetape.com/mcp

# Install the open-source MemeTape skills marketplace & plugin
/plugin marketplace add yivan26/memetape-skills
/plugin install memetape@memetape-skills
```

Then run `/mcp` inside Claude Code to sign in with your MemeTape account via OAuth 2.1.

### Option 2: Claude Web / Claude Desktop (Custom Connector)

1. Open **Settings → Connectors → Add custom connector**.
2. Paste `https://memetape.com/mcp` and save.
3. Click **Connect** and sign in with your MemeTape account (OAuth 2.1).

### Option 3: Cursor / Windsurf / JSON Config

Generate a Personal MCP Token at [https://memetape.com/mcp](https://memetape.com/mcp) and add:

```json
{
  "mcpServers": {
    "memetape": {
      "url": "https://memetape.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MEMETAPE_MCP_TOKEN"
      }
    }
  }
}
```

## Included Skills

- **`memetape-video`**: All-in-one skill to browse trending templates, check exact credit costs, collect photos via temporary upload link, confirm charges, and download finished 9:16 MP4s.
- **`pet-dance-video`**: Dedicated workflow for viral dog and cat dance/meme videos.
- **`holiday-trend-video`**: Dedicated workflow for Christmas, Birthday, and seasonal group dance videos (1–5 photos).

## Included MCP Tools

| Tool | Description |
| --- | --- |
| `list_templates` | Search live MemeTape templates by keyword, category, pet support, or photo count |
| `get_template` | Inspect exact photo roles, duration, aspect ratio, credit cost, and upload guidance |
| `get_account` | Check signed-in account email, credit balance, and top-up link |
| `create_upload_link` | Issue a 15-minute private browser upload link tailored to a template's photo slots |
| `check_upload_session` | Verify uploaded photos and get ready `upload_ids` |
| `create_video` | Start rendering (requires explicit `confirm_credits: true` and `confirm_consent: true`) |
| `get_video` | Poll render progress and retrieve signed direct MP4 download URL |

## Links

- Setup & Docs: [https://memetape.com/mcp](https://memetape.com/mcp)
- Template Catalog: [https://memetape.com/effects](https://memetape.com/effects)
- License: MIT
