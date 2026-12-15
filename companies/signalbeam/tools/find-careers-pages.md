---
name: Find careers pages
summary: Match employer domains to careers links, company names and job board providers in input order.
notes: Pass 1 to 20 bare domains. Repeat the `domain` parameter in the API or pass a `domains` array in MCP. An unknown domain has no link in the directory. Neither outcome indicates hiring activity.
capability: enrich-companies
docs: https://hiring.signalbeam.dev/docs#mcp
mcp: find_careers_pages
api: GET /api/links
updated: 2026-12-15
---
