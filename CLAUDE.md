# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Purpose

Personal n8n automation platform running in Docker. Primary workflow: daily Gmail digest sent via Telegram. n8n is the sole orchestration engine — no application code outside of Docker config and n8n workflow JSON files.

## Stack

- **n8n** (latest) — workflow automation engine, UI at `http://localhost:5678`
- **SQLite** — embedded database (default n8n, no separate service needed)
- **Docker Compose** — single container setup
- Workflows are built via the n8n UI or via the **n8n-mcp** MCP server

## Running the Stack

```bash
# First time setup
cp .env.example .env
# Edit .env: set N8N_ENCRYPTION_KEY (generate with: openssl rand -hex 32)

# Start / reload env vars
docker compose up -d

# Stop
docker compose down

# View logs
docker compose logs -f n8n

# NOTE: use "up -d" not "restart" — restart does NOT reload env vars from docker-compose.yml
```

n8n UI: `http://localhost:5678`

## Available Skills & MCP

This project has AI skills installed in `.agents/skills/`:

| Skill | When to use |
|-------|-------------|
| `n8n-mcp-tools-expert` | Using n8n-mcp MCP tools (search_nodes, validate, create workflows) |
| `n8n-workflow-patterns` | Choosing architecture for a new workflow |
| `n8n-node-configuration` | Configuring specific node operations |
| `n8n-expression-syntax` | Writing `{{ }}` expressions in workflow fields |
| `n8n-code-javascript` | Writing Code nodes in JavaScript |
| `n8n-code-python` | Writing Code nodes in Python |
| `n8n-validation-expert` | Interpreting and fixing validation errors |
| `docker-expert` | Docker/Compose changes |

**n8n MCP server** (`n8n-mcp`) is configured in `~/.claude.json` (project scope) with `N8N_API_URL` and `N8N_API_KEY` already set. All live workflow management tools are available. The n8n instance runs at `http://localhost:5678` — Docker must be running before using MCP tools.

## Building Workflows

Workflows are built iteratively via n8n-mcp tools — **not in one shot**. The typical flow:

```
search_nodes → get_node → validate_node → n8n_create_workflow
→ n8n_update_partial_workflow (iterate) → n8n_validate_workflow → activateWorkflow
```

**nodeType format matters** — two different prefixes:
- `nodes-base.gmail` → for `search_nodes`, `get_node`, `validate_node`
- `n8n-nodes-base.gmail` → for `n8n_create_workflow`, `n8n_update_partial_workflow`

`search_nodes` returns both formats in its response.

## Workflow Files

Exported workflow JSONs go in `workflows/`. The `workflows/` directory is mounted read-only into n8n (`/home/node/.n8n/workflows`). Credentials are never stored in workflow JSON files.

## Current Status

- Docker stack running (n8n, SQLite embedded)
- Credentials configured in n8n: `Gmail Personal` (OAuth2) + `Telegram Personal` (Bot API)
- n8n-mcp MCP configured with API key — ready to build workflows
- **DONE: Gmail → Telegram daily digest workflow** (ID: `Ifcnn392gBbRwj1U`)
  - Schedule: 10:00 AM Europe/Madrid
  - Fetches previous day's emails grouped by Gmail category
  - Sends formatted message via Telegram bot
  - No AI summarization — plain list of sender + subject per category
  - Max 8 emails per category, subjects truncated to 60 chars, hard cap 1550 chars
  - ⚠️ Requires network access to `api.telegram.org` — blocked on some corporate networks

## Key n8n Gotchas

- Webhook payload data is at `$json.body.field`, not `$json.field`
- Use `profile: "runtime"` when calling `validate_node`
- Include `intent` parameter in every `n8n_update_partial_workflow` call
- Auto-sanitization runs on ALL nodes on every workflow update
- Set workflow execution order to v1 (connection-based) in workflow settings
- n8n expressions do not support template literals (`\`${}\``); use string concatenation instead
- `updateNode` operation requires `updates` object, not direct `parameters` — format: `{type: "updateNode", nodeName: "...", updates: {"parameters.field": value}}`

## Gmail Node Gotchas

- `getAll` operation returns fields with capital letters: `From`, `Subject`, `To` (not lowercase)
- `labels` is an array of `{id, name}` objects — use `labels.map(l => l.id)` to get label IDs; there is no `labelIds` flat array
- Gmail category labels: `CATEGORY_PERSONAL`, `CATEGORY_SOCIAL`, `CATEGORY_PROMOTIONS`, `CATEGORY_UPDATES`, `CATEGORY_FORUMS`

## Telegram Gotchas

- Credential type in n8n: **Telegram API** — field is `accessToken` (the bot token from @BotFather)
- Chat ID is obtained by sending a message to the bot then calling `getUpdates`; if result is empty, send another message and retry immediately
- `api.telegram.org` is blocked on some corporate networks — test with: `docker exec n8n_app wget -qO- https://api.telegram.org/bot<TOKEN>/getMe`
- node: `n8n-nodes-base.telegram`, typeVersion: 1.2, operation: `sendMessage`, resource: `message`

## Docker Gotchas

- `docker compose restart` does NOT reload env vars from `docker-compose.yml`; use `docker compose up -d` instead
- `NODE_TLS_REJECT_UNAUTHORIZED=0` is required in the container to avoid SSL cert errors on networks with corporate SSL inspection
