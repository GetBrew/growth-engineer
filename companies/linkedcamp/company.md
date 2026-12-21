---
name: LinkedCamp
domain: linkedcamp.com
category: sales-engagement
tagline: LinkedIn and email outreach automation with campaigns, sequences, lead lists and a unified inbox.
docs: https://docs.linkedcamp.com/mcp/overview
github: https://github.com/LinkedCamp/linkedcamp-mcp
mcp:
  url: https://mcp.linkedcamp.com/mcp
  auth: oauth
  docs: https://docs.linkedcamp.com/mcp/overview
  notes: Streamable HTTP. OAuth 2.1 with PKCE, or an API key. MCP access requires a Pro or Agency plan.
api:
  url: https://api.linkedcamp.com/v2
  auth: api_key
  env: LINKEDCAMP_API_KEY
  header: X-Api-Key
  keyUrl: https://app.linkedcamp.com/settings/integrations?type=api
  docs: https://docs.linkedcamp.com/api-v2/overview
  notes: Every endpoint is a POST to /{tool_name}. API access needs a Pro or Agency plan and the Integrations permission. Authorization Bearer also works.
updated: 2026-12-21
---

LinkedCamp runs LinkedIn and email outreach: campaigns, sequences, lead lists,
the unified inbox, analytics, webhooks and safety controls. The hosted MCP
server exposes 133 tools at https://mcp.linkedcamp.com/mcp. The REST API v2
uses the same operations over HTTP with an API key.
