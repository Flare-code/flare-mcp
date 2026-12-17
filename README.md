# Flare MCP Server

Official remote Model Context Protocol (MCP) server for [Flare](https://developers.getflare.co.uk/) — the delivery date engine, API, and `flare.js` SDK for Shopify.

## Endpoints

- **Store MCP (OAuth 2.1, recommended):** `https://api.getflare.co.uk/mcp/store` — sign in with Shopify to configure delivery dates, cut-offs, shipping zones, product rules, API keys, checkout tests, readiness audits, and order actions (21 tools). If Flare is not installed on your store yet, the sign-in flow installs it in Preview Mode first (no charge, hidden from shoppers).
- **Public MCP (no login):** `https://api.getflare.co.uk/mcp` — read Flare docs and run sandbox availability simulations (2 tools).
- **Developer portal:** https://developers.getflare.co.uk/
- **AI spec (`llms.txt`):** https://developers.getflare.co.uk/llms.txt
- **OpenAPI 3.1 spec:** https://api.getflare.co.uk/v1/openapi.json
- **MCP Server Card:** https://api.getflare.co.uk/.well-known/mcp/server-card.json

## Quick connect (your Shopify store)

### Claude

Add `https://api.getflare.co.uk/mcp/store` under **Customize → Connectors → Add custom connector** (or install **Flare Delivery Dates** from the Claude Connectors Directory) and sign in with Shopify.

### ChatGPT

Add `https://api.getflare.co.uk/mcp/store` as a custom MCP app with OAuth authentication and sign in with Shopify.

### Grok

Add `https://api.getflare.co.uk/mcp/store` at [grok.com/connectors](https://grok.com/connectors) and sign in with Shopify.

### Claude Code

```bash
claude mcp add --transport http flare-store https://api.getflare.co.uk/mcp/store
```

### OpenAI Codex CLI

```bash
codex mcp add flare-store --url https://api.getflare.co.uk/mcp/store
```

### Grok Build

```bash
grok mcp add --transport http flare-store https://api.getflare.co.uk/mcp/store
```

### Gemini CLI

```bash
gemini extensions install https://github.com/Flare-code/flare-mcp
```

### Generic MCP JSON (Desktop clients, VS Code, Antigravity)

```json
{
  "mcpServers": {
    "flare-store": {
      "url": "https://api.getflare.co.uk/mcp/store"
    }
  }
}
```

## Docs & sandbox only (no login)

Use `https://api.getflare.co.uk/mcp` to browse Flare docs (`search_flare_docs`) and test sample dates (`simulate_flare_availability`) without connecting a store.
