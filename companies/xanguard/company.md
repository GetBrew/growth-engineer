---
name: Xanguard
domain: xanguard.tech
category: data-provider
tagline: Monitor public X (Twitter) profiles in real time over WebSocket and REST, with deleted posts, follow events, profile updates, image OCR, and twitterapi.io compatibility.
docs: https://docs.xanguard.tech/b2b/
github: https://github.com/xanguard-tech
api:
  url: https://api.xanguard.tech
  auth: api_key
  env: XANGUARD_API_KEY
  header: X-API-Key
  keyUrl: https://xanguard.tech/b2b/pricing/
  docs: https://docs.xanguard.tech/b2b/rest/
  notes: "Requires a dt_ B2B API key (also accepted as Authorization: Bearer). Passing ?api_key= on REST returns HTTP 401. Read and monitor only; cannot post, like, or send DMs. Plans are paid in SOL without auto-renewal; 24-hour evaluation keys are available via https://xanguard.tech/contact/."
status: published
updated: 2026-12-30
---

Xanguard is a real-time Twitter/X monitoring and data API built for trading bots, research tools, and alert workflows. Its B2B WebSocket delivers posts, replies, quotes, reposts, deleted posts, follow and unfollow events, new followers, and profile updates with configurable image OCR, reconnect replay (enable `late_delivery` for tweets older than 30 seconds up to 15 minutes), and drop-in twitterapi.io compatibility.

Flat-rate B2B plans start at USD 49/month for 10 tracked handles, USD 99/month for 25 handles, and USD 129/month for 50 handles, scaling up to 10,000 handles. Bulk on-demand REST lookups are available as an add-on from USD 149/month (15M credits). Live measured B2B WebSocket 7-day median detection is 196 ms (p95 411 ms, 99.9% under 1 second across 219,990 events as of 30/12/2026), published hourly at https://xanguard.tech/speed/. Xanguard is an independent service and is not affiliated with X Corp.
