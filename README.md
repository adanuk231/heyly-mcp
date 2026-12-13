# Heyly MCP - Real Phone MCP for AI Agents

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![MCP Tools: 49](https://img.shields.io/badge/MCP%20Tools-49%20%7C%205%20Resources%20%7C%204%20Prompts-10b981.svg)](https://api.heyly.ai/mcp/docs)
[![Add to Cursor](https://img.shields.io/badge/Cursor-1--Click%20Install-000000.svg)](cursor://anysphere.cursor-deeplink/mcp/install?name=heyly&config=eyJ1cmwiOiJodHRwczovL2FwaS5oZXlseS5haS9tY3AifQ%3D%3D)
[![Add to VS Code](https://img.shields.io/badge/VS%20Code-1--Click%20Install-007ACC.svg)](https://vscode.dev/redirect/mcp/install?name=heyly&config=eyJ0eXBlIjoiaHR0cCIsInVybCI6Imh0dHBzOi8vYXBpLmhleWx5LmFpL21jcCJ9)

Connect **Claude, ChatGPT, Cursor, VS Code Copilot, Claude Code, and Google Antigravity** to your real phone lines over Streamable HTTP + OAuth 2.1 (`https://api.heyly.ai/mcp`): live calls, call memory, diarized transcripts, caller dossiers, daily Brief, CRM, `#Projects`, voice agents, and WhatsApp inbox.

## 1-Click Connect

- **Universal Remote MCP URL (OAuth 2.1, PKCE + DCR + CIMD):** `https://api.heyly.ai/mcp`
- **Claude (Web, Desktop, Mobile):** Settings -> Connectors -> Add custom connector -> `https://api.heyly.ai/mcp`
- **ChatGPT:** Settings -> Apps & Connectors -> Create connector -> `https://api.heyly.ai/mcp`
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

## Capabilities (49 Tools, 5 Resources, 4 Prompts)

- **Numbers & Control Plane:** List Heyly phone numbers, inspect/update per-line policies, manage shared-line team members.
- **Calls & Transcripts:** Search and filter calls, read diarized transcripts & summaries, recording URLs, reanalyze, dial, route, or hang up.
- **Live Call Copilot:** Subscribe to active calls, stream live transcripts/insights, and send silent prompter tips or policy-gated voice whispers.
- **Daily Brief, Contacts, Tasks & #Projects:** Read your daily Brief, manage contacts, follow-up tasks, `#Projects`, action approvals, and automations.
- **Living Memory & 1M+ Caller Directory:** Query/save memory facts, pull caller dossiers, look up 1M+ businesses/callers, run hybrid semantic search.
- **Voice Agents & WhatsApp Suite:** Configure voice agents and 9-network Agent Setup, browse voices, draft/queue WhatsApp replies, and manage shared-line WhatsApp inboxes.

## Security & Privacy

- All read tools carry `readOnlyHint: true` for frictionless voice and chat auto-approval.
- All external side-effect actions (dialing, hangup, live listen, AI outbound calls, WhatsApp send, automation changes) are **OFF by default** in the per-number control plane and audited on every call.
- OAuth 2.1 with mandatory S256 PKCE, 1-hour access tokens, rotating 30-day refresh tokens, and `/oauth/revoke`.

## Machine-Readable Discovery & Links

- MCP Docs (HTML & `Accept: text/markdown`): https://api.heyly.ai/mcp/docs
- Server Card (SEP-1649): https://api.heyly.ai/.well-known/mcp/server-card.json
- Official MCP Registry Manifest: https://api.heyly.ai/server.json (`ai.heyly.api/heyly`)
- LLM Reference: https://api.heyly.ai/llms.txt & https://api.heyly.ai/llms-full.txt
- Website: https://heyly.com | Web App: https://heyly.ai/desk
- Privacy: https://heyly.com/privacy | Terms: https://heyly.com/terms | Support: support@heyly.com
