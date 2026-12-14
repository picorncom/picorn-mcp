# Picorn MCP server

Picorn is a design editor in the browser and as a desktop app, made in Switzerland. Its **hosted MCP server** lets AI agents such as Claude, ChatGPT, Cursor and Codex create **editable** social posts, carousels and flyers: real layers, text, a free photo, vector and icon library, rendered previews and a link to keep editing in Picorn.

- Docs and setup: **https://picorn.com/mcp**
- Endpoint (Streamable HTTP): `https://picorn.com/mcp`
- Account endpoint (OAuth 2.1 with dynamic client registration and PKCE): `https://picorn.com/mcp/account`
- Live tool list and input schemas: https://picorn.com/mcp/tools.json
- Full agent guide (plain text): https://picorn.com/mcp/guide.txt
- Official MCP Registry: `io.github.cueqzapper/picorn` (see [`server.json`](server.json))

> This repository holds documentation and client configuration only. Picorn is a hosted, proprietary service of SEEZ Systems GmbH (Switzerland); its source code is not public. Nothing here needs to be installed.

## Access

| Mode | How | What works |
|---|---|---|
| Anonymous | `https://picorn.com/mcp`, no header | Manual design tools, library search, layout compile and renders. Free under fair-use limits. |
| Account (OAuth) | `https://picorn.com/mcp/account` in clients with OAuth (Claude, ChatGPT, Claude Code) | Your files and projects, AI image generation and editing (uses credits), social accounts and scheduled posts. |
| Account (token) | `https://picorn.com/mcp` with `Authorization: Bearer <token>`; create the token in Picorn under Settings → Integrations → AI Agent Access (MCP) | Same as OAuth, for clients that only support headers. |

The editor itself is free. AI images need a Picorn account with credits (Pro from 9.90 USD a month; see https://picorn.com/pricing). Keep tokens out of prompts, repositories and logs; revoke them in the same settings card.

## Connect a client

**Claude (claude.ai and the desktop app):** Settings → Connectors → Add custom connector → `https://picorn.com/mcp/account`, then sign in to Picorn and confirm.

**ChatGPT:** Settings → Apps → Advanced settings → turn on Developer mode, then create an app with `https://picorn.com/mcp/account` and OAuth.

**Claude Code:**

```bash
claude mcp add --transport http picorn https://picorn.com/mcp            # anonymous
claude mcp add --transport http picorn-account https://picorn.com/mcp/account   # with your account (OAuth)
```

**Cursor** (`~/.cursor/mcp.json`) and other clients with an `mcpServers` file, see [`.mcp.json`](.mcp.json):

```json
{
  "mcpServers": {
    "picorn": { "url": "https://picorn.com/mcp" }
  }
}
```

With a personal token add `"headers": { "Authorization": "Bearer <YOUR_PERSONAL_TOKEN>" }` and keep the file out of version control.

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "picorn": { "type": "http", "url": "https://picorn.com/mcp" }
  }
}
```

**Codex:**

```bash
codex mcp add picorn --url https://picorn.com/mcp
# with your account: set PICORN_ACCESS_TOKEN in the environment, then
codex mcp add picorn-account --url https://picorn.com/mcp --bearer-token-env-var PICORN_ACCESS_TOKEN
```

After connecting, call `picorn_account_status` with `{}` to see which account (if any) the client uses.

## What agents can do (45 tools)

- **Design and edit:** create editor files and 1–20 slide carousels, add, update, align, group and delete layers and slides, render slides to images (`picorn_editor_*`, `picorn_render_svg`).
- **Picorn Blueprint Language:** read the spec and examples, compile a layout and get errors, a wireframe and a rendered preview in seconds, then turn it into an editable file (`picorn_blueprint_*`).
- **Library:** search free photos, wallpapers, vectors, icons, stickers and decorative shapes (`picorn_search_library`, `picorn_search_icons`, `picorn_search_areas`).
- **AI pictures (account, credits):** generate or edit pictures, create vector icons (`picorn_generate_image`, `picorn_edit_image`, `picorn_generate_vector_assets`).
- **Projects and campaigns:** keep related files, assets and brand colours together (`picorn_projects_*`, `picorn_campaigns_*`, `picorn_files_list`, `picorn_media_list`).
- **Publishing (account):** connect social accounts, upload existing MP4/WebM/MOV videos, schedule, list and cancel posts (`picorn_social_accounts_connect`, `picorn_posts_*`).

The MCP server does not generate or render videos; it publishes videos you already have. Destructive tools (delete, cancel) carry `destructiveHint`, read-only tools `readOnlyHint`. The authoritative list is always `tools/list` or https://picorn.com/mcp/tools.json.

See [`examples/prompts.md`](examples/prompts.md) for prompts to try.

## Try it on Glama

[![Picorn MCP connector](https://glama.ai/mcp/connectors/io.github.cueqzapper/picorn/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.cueqzapper/picorn)

On the [Glama listing](https://glama.ai/mcp/connectors/io.github.cueqzapper/picorn) you can browse the server's tools, check its quality score and test it online with the [MCP Inspector](https://glama.ai/mcp/inspector) before connecting a client.

## Support

- Website: https://picorn.com
- Privacy: https://picorn.com/privacy · Terms: https://picorn.com/terms
- Issues with this documentation: open an issue in this repository.
