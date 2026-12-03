---
name: stitch-ui
description: Generate a mobile or web UI screen with Google Stitch. Use when the user asks for a Stitch design, a UI mock from a prompt, or says "stitch this screen". Needs STITCH_API_KEY. Without a key, explain setup and stop.
---

# Stitch UI

AntiGem's Stitch MCP preset ([user_docs/09](https://github.com/SantoshKurmi/antigem/blob/main/user_docs/09-mcp-servers-and-tools.md)).
Endpoint: `https://stitch.googleapis.com/mcp`
Header: `X-Goog-Api-Key: $STITCH_API_KEY`

## If the MCP tools are missing

Do not invent tools. Check the key:

```bash
python3 -c 'import os; print("set" if os.environ.get("STITCH_API_KEY") else "MISSING")'
```

If missing: tell the user to `export STITCH_API_KEY=...` (or put it in their shell profile, not in this plugin) and stop.

## If the MCP tools are present

Call them. Prefer the server's own tool names. Do not guess a tool that was not listed.

## If you must call the endpoint without MCP

Stdlib urllib POST to `https://stitch.googleapis.com/mcp` with the header.
If the endpoint answers 401/403/404, report the status and stop. Do not scrape.

## Procedure

1. Confirm the key exists.
2. One screen per request. The user said "a login screen": generate that screen, not a whole app.
3. Save any returned HTML/PNG under the current project's `design/` folder.
4. Never print the API key.

## Hard rules

- No key, no work. Do not ask the user to paste the key into chat.
- Attribution: AntiGem Stitch preset. Not affiliated with Google.
