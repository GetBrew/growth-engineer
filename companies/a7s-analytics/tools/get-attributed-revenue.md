---
name: Get attributed revenue
summary: Returns verified net revenue, orders, renewals, and refunds attributed by first-touch source, channel, landing page, or country.
notes: "Call `list_sites` or `GET /sites` first to get `site_id`. Group with `by` (`source` default, `channel`, `page`, or `country`). Native payment connectors (Stripe, Creem, Waffo, Dodo Payments) require an Indie or Pro plan."
capability: track-revenue
docs: https://a7s.ai/docs/api#revenue
mcp: get_revenue
api: GET /sites/{site_id}/stats/revenue
updated: 2026-12-14
---
