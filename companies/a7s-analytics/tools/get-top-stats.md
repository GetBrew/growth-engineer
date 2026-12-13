---
name: Get top traffic stats
summary: Returns headline human visitors, page views, AI visits, AI traffic share, AI-referred human visitors, and revenue with period-over-period comparisons.
notes: "Call `list_sites` or `GET /sites` first to get `site_id`. Supports `period` (default `30d`), `compare` (`previous`, `dow`, `yoy`), and `lens` (`all`, `human`, `ai`)."
capability: analyze-product-usage
docs: https://a7s.ai/docs/api#headline-numbers
mcp: get_top_stats
api: GET /sites/{site_id}/stats/top
updated: 2026-12-14
---
