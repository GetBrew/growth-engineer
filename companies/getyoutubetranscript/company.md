---
name: GetYouTubeTranscript
domain: getyoutubetranscript.com
category: data-provider
tagline: YouTube transcripts, search and channel data for agents, from one API, MCP server or CLI.
docs: https://getyoutubetranscript.com/docs
github: https://github.com/tubeagentkit
mcp:
  url: https://getyoutubetranscript.com/api/mcp
  auth: oauth
  docs: https://github.com/tubeagentkit/youtube-mcp
cli:
  install: npm install -g @tubeagentkit/cli
  binary: gyt
  auth: api_key
  env: GYT_API_KEY
  keyUrl: https://getyoutubetranscript.com/dashboard
  docs: https://github.com/tubeagentkit/youtube-transcript-cli
api:
  url: https://getyoutubetranscript.com/api/v1
  auth: api_key
  env: GYT_API_KEY
  keyUrl: https://getyoutubetranscript.com/dashboard
  docs: https://getyoutubetranscript.com/docs
  notes: "Most calls cost 1 credit, AI transcripts 3 per minute of video; failed requests cost nothing. `GET /credits` is free, the cheapest check of a key. API and MCP sign-ups get 100 free credits without a card; on the website they come with a trial that asks for one."
status: published
updated: 2026-12-30
---

GetYouTubeTranscript returns the transcript of a YouTube video as text or JSON,
with optional timestamps, in any caption language the video has. It also
searches YouTube and lists a channel's uploads and a playlist's videos, so an
agent can research what creators and competitors say in their videos. It reads
the captions a video already has, and can transcribe the audio when there are
none.
