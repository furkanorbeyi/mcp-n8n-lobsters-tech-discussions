# Lobste.rs Senior Engineering Discussions Feed — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://lobste.rs/hottest.json` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/lobsters-tech-discussions
- **Apify Actor ID:** `furkan_orbeyi/lobsters-tech-discussions`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-lobsters-tech-discussions": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/lobsters-tech-discussions"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "short_id": "fo3c2p",
  "created_at": "2026-12-13T02:37:00.928-06:00",
  "title": "And now we are Rust",
  "url": "https://www.patreon.com/bcachefs/posts/and-now-we-are-178028089",
  "score": 49,
  "flags": 3,
  "comment_count": 8,
  "description": "",
  "description_plain": "",
  "submitter_user": "diktomat",
  "user_is_author": false,
  "tags": [
    "release",
    "rust"
  ],
  "short_id_url": "https://lobste.rs/s/fo3c2p",
  "comments_url": "https://lobste.rs/s/fo3c2p/now_we_are_rust",
  "_sourceUrl": "https://lobste.rs/hottest.json",
  "_extractedAt": "2026-12-13T21:23:51.548Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~lobsters-tech-discussions/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
