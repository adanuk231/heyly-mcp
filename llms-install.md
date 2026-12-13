# Installing Heyly MCP (For AI Agents)

For an AI agent asked to connect itself to the user's Heyly real phone lines, live call copilot, transcripts, memory, CRM, and WhatsApp inbox.

## Endpoint (Streamable HTTP + OAuth 2.1)
- **URL:** `https://api.heyly.ai/mcp`
- **Auth:** OAuth 2.1 (S256 PKCE + Dynamic Client Registration + Client ID Metadata Document). No manual API key required; the client opens a 1-click Heyly sign-in & consent page.

## Connect Commands
- **Claude Code:**
  ```bash
  claude mcp add --transport http heyly https://api.heyly.ai/mcp
  ```
- **Google Antigravity:**
  ```bash
  agy plugin install https://github.com/adanuk231/heyly-mcp
  ```
- **Claude Code Plugin Marketplace:**
  ```text
  /plugin marketplace add adanuk231/heyly-mcp
  /plugin install heyly@heyly
  ```
- **Generic `.mcp.json` / Cursor / VS Code:**
  ```json
  {
    "mcpServers": {
      "heyly": {
        "type": "http",
        "url": "https://api.heyly.ai/mcp"
      }
    }
  }
  ```

## Full Docs & Discovery
- Full Markdown docs: `https://api.heyly.ai/llms-full.txt`
- Server Card: `https://api.heyly.ai/.well-known/mcp/server-card.json`
