---
name: Get AI readers
summary: Returns automated AI clients and bots reading a site, grouped by vendor and class with visit counts, distinct pages, and last-seen timestamps.
notes: "Call `list_sites` or `GET /sites` first to get `site_id`. Classifies clients as `ai_crawler`, `ai_fetch`, `ai_agent`, or `bot`, up to 500 rows. Supports `period=realtime` for the last 30 minutes."
capability: track-ai-visibility
docs: https://a7s.ai/docs/api#ai-readers
mcp: get_ai_readers
api: GET /sites/{site_id}/stats/ai-readers
updated: 2026-12-14
---
