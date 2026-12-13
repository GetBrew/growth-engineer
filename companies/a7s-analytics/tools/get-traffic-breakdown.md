---
name: Get traffic breakdown
summary: Returns ranked traffic rows broken down by one dimension such as source, channel, page, country, device, or AI agent.
notes: "Call `list_sites` or `GET /sites` first to get `site_id`. Pass a dimension (`dim` in HTTP API: `source`, `channel`, `page`, `country`, `agent`, etc.); defaults to `limit=100` (max `1000`). Supports `period=realtime` for the last 30 minutes."
capability: analyze-product-usage
docs: https://a7s.ai/docs/api#top-values
mcp: get_breakdown
api: GET /sites/{site_id}/stats/breakdown
updated: 2026-12-14
---
