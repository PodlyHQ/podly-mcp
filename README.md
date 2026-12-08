# Podly MCP Server

[![Podly MCP connector](https://glama.ai/mcp/connectors/co.podly/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/co.podly/mcp)

Connect AI assistants (**Claude**, **ChatGPT**, **Cursor**, **Grok Bot**, **VS Code**, **Claude Code**, **Codex**) directly to Podly's Amazon Merch on Demand database (50M+ products), Trending Search, Recent Sellers, Merch Archive, historical BSR and price tracking, and Podly Design.

- **Remote MCP URL:** `https://app.podly.co/mcp/podly`
- **Transport:** Streamable HTTP with OAuth 2.1 (PKCE + Dynamic Client Registration)
- **Official MCP Registry:** `co.podly/mcp`
- **Docs & Guides:** [podly.co/features/mcp](https://podly.co/features/mcp/)

## Quick setup

### Claude (Web, Desktop, Mobile)
1. Open **Settings -> Connectors -> Add custom connector**.
2. Enter URL: `https://app.podly.co/mcp/podly`
3. Click **Connect** and sign in with your Podly account (free AI trial included).

### ChatGPT
1. Open **Settings -> Apps & Connectors -> Create** (or `chatgpt.com/plugins`).
2. Enter MCP Server URL: `https://app.podly.co/mcp/podly` with OAuth authentication.
3. Authorize with your Podly account.

### Claude Code
```bash
claude mcp add --transport http podly https://app.podly.co/mcp/podly
```

### Cursor / VS Code
Add a Streamable HTTP MCP server pointing to `https://app.podly.co/mcp/podly` and complete the OAuth sign-in flow.

## Available tools

### Product research (Free AI trial and paid plans)
- `search-products-tool`: Search 50M+ Amazon Merch on Demand products by keyword, marketplace (USA, UK, Germany, France, Italy, Spain), and product type. Paid plans also filter by current BSR, 30-day average BSR, BSR improvement (%), and publication date, and sort by BSR, trend growth, newest, rating, or reviews.
- `get-product-tool`: Fetch structured details for a specific product ID.
- `get-product-history-tool`: Retrieve up to 90 historical BSR, price, and review data points across selectable time windows.
- `get-usage-tool`: Check your current Podly account limits and MCP usage.

### Advanced trend & archive research (Paid plans)
- `trending-products-tool`: Pull Podly Trending Search across a marketplace and product type without needing a keyword first (winners, losers, or winners by BSR, with BSR, average BSR, and change % ranges).
- `recent-sellers-tool`: Find recently published Merch products (last 1 to 30 days) that already have a sales rank, optionally narrowed by keyword, product type, marketplace, and max BSR.
- `search-archive-tool`: Query the historical Merch Archive for the best sellers of any past day or inclusive date range up to 31 days.

### Podly Design (Paid plans)
Paid Podly accounts (Individual, Business, and Enterprise) also unlock Podly Design tools for generating 4500x5400 transparent PNGs, background removal, upscaling, vectorization, collections, and print-ready exports using your standard design credits.

## Plan limits
- **Free ($0, no time limit):** daily research trial (40 products/day, 120/month) covering keyword search, product details, rank history, and usage.
- **Individual ($19/month):** 300 products/day (3,000/month), all 7 research tools, and Podly Design.
- **Business ($29/month):** 1,000 products/day (10,000/month), all 7 research tools, and Podly Design.
- **Enterprise ($49/month):** 2,000 products/day (20,000/month), all 7 research tools, and Podly Design.

## Links
- [Podly MCP Overview](https://podly.co/features/mcp/)
- [How to use Claude for Merch by Amazon research](https://podly.co/blog/how-to-use-claude-for-merch-by-amazon-research/)
- [How to use ChatGPT for POD niche research](https://podly.co/blog/how-to-use-chatgpt-for-print-on-demand-niche-research/)
- [Best MCP servers for Amazon Merch and POD sellers](https://podly.co/blog/best-mcp-servers-for-amazon-merch-and-pod-sellers/)
- [How to automate Merch trademark checks with AI](https://podly.co/blog/how-to-automate-merch-by-amazon-trademark-checks-with-ai/)
