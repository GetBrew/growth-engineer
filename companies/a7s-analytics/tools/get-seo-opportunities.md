---
name: Get SEO opportunities
summary: "Returns four automated Google Search Console SEO radars for a site: Striking Distance, AI Overview Risk, Content Decay, and Keyword Cannibalization."
notes: "Call `list_sites` or `GET /sites` first to get `site_id`; requires Google Search Console connected under Integrations. For the HTTP API, pass `view=opportunities` (the endpoint defaults to `view=summary`)."
capability: research-keywords
docs: https://a7s.ai/docs/api#google-search-console
mcp: get_seo_opportunities
api: GET /sites/{site_id}/stats/gsc
updated: 2026-12-14
---
