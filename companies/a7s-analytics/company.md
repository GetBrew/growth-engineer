---
name: A7s Analytics
domain: a7s.ai
category: product-analytics
tagline: Web analytics for human visitors, AI crawlers, Search Console SEO opportunities, and attributed revenue.
docs: https://a7s.ai/docs
github: https://github.com/A7s-AI/a7s
mcp:
  url: https://a7s.ai/mcp
  auth: oauth
  docs: https://a7s.ai/docs/mcp
  notes: "OAuth 2.1 defaults to `stats:read`, with optional `site:write` and `intelligence:spend` scopes; workspace API keys also work. Shares monthly query quota with the HTTP API (Free 100/mo, Indie 1,000/mo, Pro 10,000-500,000/mo); `list_sites` is exempt from quota."
api:
  url: https://a7s.ai/api
  auth: api_key
  env: A7S_API_KEY
  docs: https://a7s.ai/docs/api
  notes: "Read-only workspace bearer token (`a7s_...`, created under Settings -> API Keys). Call `GET /sites` first for `site_id`. Shares monthly query quota with MCP; limited to 60 req/10s and 600 req/hr (15s timeout). Public dashboards require no credentials."
status: published
updated: 2026-12-14
---

A7s Analytics (A7s.ai) is a web analytics platform built for both human visitors and automated AI traffic. It tracks human visitors and page views alongside AI crawlers, live fetchers, browser agents, and AI-referred human visits, and joins site analytics with Google Search Console data to surface SEO opportunity radars.

The hosted MCP server and read-only HTTP API expose the same dashboard metrics for each workspace. The Free plan ($0, 100K human page views/month, 5 sites, 1 seat, 30-day raw retention) covers core web, AI reader, and Search Console reporting; native payment revenue connectors (Stripe, Creem, Waffo, Dodo Payments) are included on Indie ($9/month or $90/year) and Pro ($19+/month) plans, and permanent Cloudflare edge log archiving is available on Pro.
