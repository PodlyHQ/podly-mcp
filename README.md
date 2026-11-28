# Podly MCP Server

[![Podly MCP connector](https://glama.ai/mcp/connectors/co.podly/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/co.podly/mcp)

Connect AI assistants (**Claude**, **ChatGPT**, **Cursor**, **VS Code**, **Claude Code**) directly to Podly's Amazon Merch on Demand database (50M+ products), historical BSR and price tracking, and Podly Design.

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
1. Open **Settings -> Apps & Connectors -> Create** (Developer Mode).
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
- `search-products-tool`: Search 50M+ Amazon Merch on Demand products by keyword, marketplace (USA, UK, Germany, France, Italy, Spain), and product type.
- `get-product-tool`: Fetch structured details for a specific product ID.
- `get-product-history-tool`: Retrieve up to 90 historical BSR, price, and review data points across selectable time windows.
- `get-usage-tool`: Check your current Podly account limits and MCP usage.

### Podly Design (Paid plans)
Paid Podly accounts also unlock Podly Design tools for generating 4500x5400 transparent PNGs, background removal, upscaling, vectorization, collections, and print-ready exports.

## Links
- [Podly MCP Overview](https://podly.co/features/mcp/)
- [How to use Claude for Merch by Amazon research](https://podly.co/blog/how-to-use-claude-for-merch-by-amazon-research/)
- [How to use ChatGPT for POD niche research](https://podly.co/blog/how-to-use-chatgpt-for-print-on-demand-niche-research/)
- [How to automate Merch trademark checks with AI](https://podly.co/blog/how-to-automate-merch-by-amazon-trademark-checks-with-ai/)
