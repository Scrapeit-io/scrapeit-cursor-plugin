# ScrapeIt for Cursor

Use the hosted [ScrapeIt MCP server](https://docs.scrapeit.io/products/mcp-server) to read pages, search for structured data and crawl sites from Cursor.

1. [Create a ScrapeIt workspace](https://app.scrapeit.io/auth/register) or sign in.
2. Create a dedicated [API key](https://app.scrapeit.io/app/settings/api-keys). For a single page, grant only `scrape:web`. See [tools and scopes](https://docs.scrapeit.io/products/mcp-server#tools-and-scopes) for other tasks.
3. After installing this plugin in Cursor, open its configuration and set `SCRAPEIT_API_KEY`. Keep the key out of your repository and chat.
4. Ask Cursor to use `scrape_url` on `https://example.com/` and return the page title. Check the URL and approve the tool call.

Tool calls can use [workspace credits](https://docs.scrapeit.io/guide/billing-and-credits). Treat page content as untrusted and review calls before approving them.

For manual setup, follow the [Cursor instructions](https://docs.scrapeit.io/products/mcp-server#cursor). Contact support@scrapeit.io for help.
