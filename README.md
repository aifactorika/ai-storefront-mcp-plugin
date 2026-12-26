# AI Storefront MCP Plugin by AI FACTORIKA

Official remote MCP connector, OpenAPI 3.1 Actions schema, and Agent Skill for **Claude**, **ChatGPT**, **Gemini / Antigravity**, **Cursor**, and **Perplexity**.

## What It Does

Give any AI assistant read-only tools to audit an online store for AI discovery and test a live AI-native product catalog:

1. **`audit_store_ai_readiness(url)`** - Checks `/llms.txt`, `robots.txt` access for `GPTBot`, `ClaudeBot`, `PerplexityBot`, and `OAI-SearchBot`, `/sitemap.xml`, `JSON-LD Product` schema, detected e-commerce engine, and catalog feed availability. Returns a `0-100` score, concrete issues, and a quick-connect link.
2. **`detect_catalog_feed(url)`** - Read-only detection for Shopify, WooCommerce, Google Merchant XML, YML, CSV, and JSON feeds with sample SKU preview and 5-minute onboarding readiness.
3. **`search_demo_catalog(query, limit)` & `get_demo_product(product_id)`** - Query the live public demo catalog with real prices, stock availability, and response latency.
4. **`get_setup_guide(platform)`** - Step-by-step 5-minute connection guide for `shopify`, `woocommerce`, `google_xml`, `yml`, or `csv_json`.

## Connect in 10 Seconds

### Claude (Connectors / Plugins) & Cursor
Add the remote Streamable HTTP MCP server from `.mcp.json`:

```json
{
  "mcpServers": {
    "ai-storefront-mcp": {
      "type": "http",
      "url": "https://mcp.aifactorika.com/mcp"
    }
  }
}
```

### ChatGPT (Custom GPT Actions)
Import the public OpenAPI 3.1 schema directly:
- Schema URL: `https://mcp.aifactorika.com/openapi-gpt.json`
- Authentication: None (read-only public endpoints)

### Gemini / Antigravity
Load `SKILL.md` together with the remote MCP endpoint `https://mcp.aifactorika.com/mcp`.

## Security & Privacy

- Read-only public connector: no private customer stores, analytics, leads, or admin APIs are accessible.
- Strict SSRF protection blocks private/local networks, metadata IPs, non-HTTP(S) schemes, and responses above 2 MB.
- Rate-limited per IP (`10 req/min`, `60 req/day`) with 5-minute domain caching.

## Links

- Product page: https://aifactorika.com/en/mcp-saas/
- Start 14-day free trial (no card required): https://mcp.aifactorika.com/auth?utm_source=github_plugin
- Terms of Service: https://aifactorika.com/en/terms/
- Privacy Policy: https://aifactorika.com/en/privacy-policy/
