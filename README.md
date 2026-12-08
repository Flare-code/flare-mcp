# Flare MCP Server

Official remote Model Context Protocol (MCP) server for [Flare](https://developers.getflare.co.uk/) — the delivery date engine, API, and `flare.js` SDK for Shopify.

- **Endpoint (Streamable HTTP, no auth):** `https://api.getflare.co.uk/mcp`
- **Developer portal:** https://developers.getflare.co.uk/
- **AI spec (`llms.txt`):** https://developers.getflare.co.uk/llms.txt
- **OpenAPI 3.1 spec:** https://api.getflare.co.uk/v1/openapi.json
- **MCP Server Card:** https://api.getflare.co.uk/.well-known/mcp/server-card.json

## Quick connect

### Claude Code

```bash
claude mcp add --transport http flare https://api.getflare.co.uk/mcp
```

### OpenAI Codex CLI

```bash
codex mcp add flare --url https://api.getflare.co.uk/mcp
```

### Gemini CLI

```bash
gemini extensions install https://github.com/Flare-code/flare-mcp
```

### Claude & ChatGPT (Connectors / Apps)

Add a custom remote MCP connector pointing to:

```text
https://api.getflare.co.uk/mcp
```

### Generic MCP JSON (Claude Desktop, Antigravity, VS Code, Cursor)

```json
{
  "mcpServers": {
    "flare": {
      "url": "https://api.getflare.co.uk/mcp"
    }
  }
}
```

## Available tools & resources

### Tools (read-only, no authentication)

- **`search_flare_docs`** — Search Flare's Shopify delivery date API, `flare.js` SDK, and integration guides: custom date pickers, product/collection ETAs, Shop Pay & Apple Pay checkout validation, hold and release orders until ship date, Draft Orders & POS, B2B/Klaviyo/Merchant Center feeds, and why custom delivery date builds break.
- **`simulate_flare_availability`** — Simulate `POST /v1/availability` and `POST /v1/selection` payloads (including `cartAttributes[]`) across standard, location-based (`rate_first` / `date_first`), +2-day prep, digital, capacity-full, and unserviceable postcode scenarios with zero signup.

### Resources

- `flare://llms.txt` — Complete Markdown API & SDK specification
- `flare://v1/openapi.json` — OpenAPI 3.1 schema
- `flare://v1/flare.d.ts` — TypeScript definitions for `flare.js` / `flare.mjs`

## Links

- [Quickstart](https://developers.getflare.co.uk/docs/quickstart)
- [Why custom delivery date builds break](https://developers.getflare.co.uk/docs/why-custom-builds-break)
- [Hold and release orders until ship date](https://developers.getflare.co.uk/docs/hold-and-release)
- [Checkout validation (Shop Pay & Apple Pay)](https://developers.getflare.co.uk/docs/checkout-validation)
- [Shopify App Store](https://apps.shopify.com/delivery-date-picker)
- [Flare Help Centre](https://help.getflare.co.uk/)
