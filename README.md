# Flare MCP Server

Official remote Model Context Protocol (MCP) server and agent skill for [Flare](https://developers.getflare.co.uk/) — the delivery date engine, API, and `flare.js` SDK for Shopify.

## Install the agent skill

Install Flare's setup skill in Claude Code, Codex, Antigravity, Grok Build, Cursor, Gemini CLI, VS Code, or any compatible coding agent:

```bash
npx skills add Flare-code/flare-mcp
```

Or point any AI assistant at the hosted guide:

```text
https://developers.getflare.co.uk/SKILL.md
```

## Endpoints & directories

- **Store MCP (OAuth 2.1, recommended):** `https://api.getflare.co.uk/mcp/store` — sign in with Shopify to configure delivery dates, cut-offs, shipping zones, product rules, API keys, checkout tests, readiness audits, and order actions (21 tools). If Flare is not installed yet, OAuth installs it in Preview Mode first (no charge, hidden from shoppers).
- **Public MCP (no login):** `https://api.getflare.co.uk/mcp` — search Flare docs and run sandbox availability simulations (2 tools).
- **Claude Connector:** https://claude.ai/directory/flare-store
- **ChatGPT Plugin:** https://chatgpt.com/plugins/plugin_asdk_app_6b17f27b58a08191847859d5ff9593d9
- **Glama:** https://glama.ai/mcp/connectors/uk.co.getflare.api/flare-store-mcp
- **Developer portal:** https://developers.getflare.co.uk/
- **Agent skill (`SKILL.md`):** https://developers.getflare.co.uk/SKILL.md
- **AI spec (`llms.txt`):** https://developers.getflare.co.uk/llms.txt
- **OpenAPI 3.1 spec:** https://api.getflare.co.uk/v1/openapi.json
- **MCP Server Card:** https://api.getflare.co.uk/.well-known/mcp/server-card.json

## Quick connect (your Shopify store)

### Hosted assistants

- **Claude:** Open https://claude.ai/directory/flare-store and click **Connect** (or add `https://api.getflare.co.uk/mcp/store` under **Customize → Connectors → Add custom connector**).
- **ChatGPT:** Open https://chatgpt.com/plugins/plugin_asdk_app_6b17f27b58a08191847859d5ff9593d9 and sign in with Shopify.
- **Grok:** Add `https://api.getflare.co.uk/mcp/store` at https://grok.com/connectors and sign in with Shopify.

### Local coding agents

```bash
# Claude Code
claude mcp add --transport http flare-store https://api.getflare.co.uk/mcp/store

# OpenAI Codex CLI
codex mcp add flare-store --url https://api.getflare.co.uk/mcp/store

# Antigravity
agy mcp add --type http flare-store https://api.getflare.co.uk/mcp/store

# Grok Build
grok mcp add --transport http flare-store https://api.getflare.co.uk/mcp/store

# Gemini CLI
gemini extensions install https://github.com/Flare-code/flare-mcp

# Hermes
hermes mcp add flare-store --url https://api.getflare.co.uk/mcp/store

# OpenClaw
openclaw mcp add flare-store --url https://api.getflare.co.uk/mcp/store --transport streamable-http

# Pi
pi mcp add flare-store https://api.getflare.co.uk/mcp/store
```

### Generic MCP JSON (Cursor, VS Code, desktop clients)

```json
{
  "mcpServers": {
    "flare-store": {
      "type": "http",
      "url": "https://api.getflare.co.uk/mcp/store"
    }
  }
}
```

## Pairing with Shopify MCP (`https://mcp.shopify.com`)

Shopify MCP creates a temporary, unsaved store and cannot install apps or run checkout validation. Finish products and theme layout first, save the store via Shopify's save link, then connect Flare Store MCP above (alongside Shopify's hosted connector, Sidekick, or `npx skills add shopify/shopify-ai-toolkit`). See https://developers.getflare.co.uk/docs/shopify-mcp.

## Docs & sandbox only (no login)

Use `https://api.getflare.co.uk/mcp` to browse Flare docs (`search_flare_docs`) and test sample dates (`simulate_flare_availability`) without connecting a store.
