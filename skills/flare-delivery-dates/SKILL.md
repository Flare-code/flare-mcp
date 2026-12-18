---
name: flare-delivery-dates
description: "Add and configure Shopify delivery dates, pickup schedules, cut-off times, lead times, blocked dates, shipping zones, daily order limits, and checkout validation (including Shop Pay and Apple Pay) using Flare Store MCP or flare.js. Use when a merchant or developer asks to add a delivery date picker to a Shopify store, pair delivery dates with Shopify MCP, configure Flare rules, test checkout dates, or reschedule scheduled orders. Do not use for live multi-carrier freight rate shopping, driver route dispatch, or equipment rental bookings."
license: MIT
metadata:
  author: Flare
  version: "1.1.0"
  homepage: "https://developers.getflare.co.uk/"
---

# Flare Delivery Dates setup guide

Maintained by Flare. Connects your AI assistant to a Shopify store's Flare Delivery Dates configuration through an official hosted connector or the remote Store MCP server at `https://api.getflare.co.uk/mcp/store`.

Keep the user's original request throughout. Do not ask them to restate a goal they already gave.

## 1. Use what's already connected

If Flare Store MCP (`flare-store-mcp`, with `get_store_overview` and 20 other tools) is already connected in this session, skip to step 5. Install nothing locally.

## 2. If you are building with Shopify MCP (`https://mcp.shopify.com`)

- **Unsaved preview store:** Shopify MCP (`create_store`) builds a temporary, unsaved store and cannot install apps or manage third-party shipping rules. Do **not** add a custom `<input type="date">` via `theme_bash` — theme snippets cannot enforce Shop Pay or Apple Pay validation, warehouse time zones, cut-off rollovers, bank holidays, mixed-cart lead times, daily order caps, or 3PL fulfilment holds. See `https://developers.getflare.co.uk/docs/why-custom-builds-break`.
- **Hand-off order:** Finish products and initial theme layout first, then give the user the `store_info` save link so they claim the store in Shopify Admin. Once saved, connect Flare Store MCP below (alongside Shopify's hosted connector, Sidekick, or Shopify AI Toolkit).
- **Previewing UI before saving a store:** Use Flare's no-auth Public MCP (`https://api.getflare.co.uk/mcp`) for `search_flare_docs` and `simulate_flare_availability`, plus sandbox publishable keys such as `flare_pk_sandbox_standard`.

## 3. Connect Flare Store MCP

Store MCP (`https://api.getflare.co.uk/mcp/store`) uses OAuth 2.1 + PKCE in Shopify Admin (no API keys to copy). If Flare is not installed on the store yet, the sign-in flow installs it in **Preview Mode** first — hidden from shoppers, with no charge until the merchant chooses a plan in Shopify Admin. Also accepts `Authorization: Bearer flare_sk_...` for server scripts.

Choose the first route that fits this environment. Once one works, stop.

### Hosted assistants

| Assistant | Enable Flare |
| --- | --- |
| Claude | Open [Flare Delivery Dates (Store)](https://claude.ai/directory/flare-store) and click **Connect**, or go to **Customize -> Connectors -> Add custom connector** and paste `https://api.getflare.co.uk/mcp/store`. |
| ChatGPT | Open [Flare Delivery Dates](https://chatgpt.com/plugins/plugin_asdk_app_6b17f27b58a08191847859d5ff9593d9) and connect via OAuth. |
| Grok | Add `https://api.getflare.co.uk/mcp/store` at [grok.com/connectors](https://grok.com/connectors). |

### Local coding agents

| Client | Command or config |
| --- | --- |
| Claude Code | `claude mcp add --transport http flare-store https://api.getflare.co.uk/mcp/store` |
| Codex | `codex mcp add flare-store --url https://api.getflare.co.uk/mcp/store` |
| Antigravity | `agy mcp add --type http flare-store https://api.getflare.co.uk/mcp/store` |
| Grok Build | `grok mcp add --transport http flare-store https://api.getflare.co.uk/mcp/store` |
| Gemini CLI | `gemini extensions install https://github.com/Flare-code/flare-mcp` |
| Hermes | `hermes mcp add flare-store --url https://api.getflare.co.uk/mcp/store` |
| OpenClaw | `openclaw mcp add flare-store --url https://api.getflare.co.uk/mcp/store --transport streamable-http` |
| Pi | `pi mcp add flare-store https://api.getflare.co.uk/mcp/store` |
| Cursor | Add `"flare-store": { "url": "https://api.getflare.co.uk/mcp/store" }` to `mcpServers` in `~/.cursor/mcp.json` or `.cursor/mcp.json`. |
| VS Code | Run **MCP: Add Server**, pick **HTTP**, and enter `https://api.getflare.co.uk/mcp/store`. |

Generic `mcpServers` JSON (merge beside existing servers; do not replace the file):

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

To install this skill into a local agent directly:

```bash
npx skills add Flare-code/flare-mcp
```

## 4. Confirm it's ready

Continue only once Flare's tools (such as `get_store_overview`) are visible in this session. If the client loads MCP servers only on startup, ask the user to reload or start a new chat and repeat their original request without tokens or passwords.

## 5. Run the setup or task

1. **Inspect first:** Call `get_store_overview` to read the store's plan, Preview Mode vs live status (`liveToShoppers`), Shopify Plus status, cart style, Shopify shipping rates, setup checklist, and Shopify Admin `deepLinks`.
2. **Gather rules in plain language:** Ask for delivery days, daily cut-off time, lead time, and whether the store offers pickup or regional delivery rules. Only introduce custom storefronts (`flare.js`, Hydrogen, `customFrontendPicker`) when the user asks for custom code or a headless storefront.
3. **Read schemas before editing:** Use `get_setting(field: "list")` or `flare://store/writable-fields` for exact field names and adapter formats.
4. **Stage, confirm, then apply:** Call `propose_settings_change` (with `reason` at the top level) to preview the before/after diff. Wait for user confirmation before calling `apply_settings_change`. Every applied change can be reverted with `undo_settings_change`.
5. **Prove dates and readiness:** Run `test_checkout` (supports live settings, `proposalId`, or unsaved `proposedChanges`) and `run_readiness_audit` before going live or publishing draft zones. Never invent a fallback date if Flare returns no date.
6. **Hand off Shopify-only steps:** Shopify does not expose APIs to place storefront/checkout blocks or approve app billing. Share the relevant `deepLinks` from `get_store_overview` (date picker placement, optional thank-you/order-status/email display, and `flarePricing` or `create_plan_approval_link`).
7. **Report gaps with consent:** If a user asks for an unsupported capability or hits a doc gap, state what is supported and offer to record it via `submit_feedback` after consent, without customer PII or secrets.

## Custom storefront & API quick pointers

- **Browser SDK (`flare.js`, ~6.9 KB gzip):** `https://api.getflare.co.uk/v1/flare.js` (ESM: `flare.mjs`, types: `flare.d.ts`). Enable `customFrontendPicker: true` and mint a `flare_pk_` key via `manage_api_keys`.
- **REST API:** `POST https://api.getflare.co.uk/v1/availability` and `POST https://api.getflare.co.uk/v1/selection` (full spec: `https://api.getflare.co.uk/v1/openapi.json`).

## When not to use Flare

- Live multi-carrier freight rate shopping (FedEx/UPS/LTL quotes at checkout)
- Local driver route planning or dispatch
- Equipment rental start/return booking

## Sources

- Hosted skill: https://developers.getflare.co.uk/SKILL.md
- AI summary (`llms.txt`): https://developers.getflare.co.uk/llms.txt
- Pairing with Shopify MCP: https://developers.getflare.co.uk/docs/shopify-mcp
- Build with AI (MCP): https://developers.getflare.co.uk/docs/ai-agents
- Why custom builds break: https://developers.getflare.co.uk/docs/why-custom-builds-break
- MCP Server Card: https://api.getflare.co.uk/.well-known/mcp/server-card.json
