---
name: Look up an X profile
summary: Returns one public X (Twitter) profile by handle via Xanguard's live REST lookup endpoint.
notes: "Requires a dt_ API key sent via X-API-Key or Authorization: Bearer. For bulk lookups, see GET /twitter/user/info in the REST Data add-on docs."
capability: enrich-contacts
docs: https://docs.xanguard.tech/b2b/rest/#rest-profile-lookup
api: GET /v1/dt/profile-lookup/{handle}
updated: 2026-12-30
---
