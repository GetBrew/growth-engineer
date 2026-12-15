---
name: Count openings at one company
summary: Count job openings at one employer, with a board link, check time and up to three examples.
notes: Set `domain` to a bare employer domain and optionally pass a literal phrase in `title`. A checked board can return zero matches. Unknown coverage returns null counts.
capability: enrich-companies
docs: https://hiring.signalbeam.dev/docs#mcp
mcp: get_company_hiring
api: GET /api/company
updated: 2026-12-15
---
