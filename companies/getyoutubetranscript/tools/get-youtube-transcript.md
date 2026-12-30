---
name: Get a YouTube transcript
summary: Returns the transcript of one YouTube video, from a URL or video ID, with optional per-line timestamps and a caption language.
notes: "Costs 1 credit. Without captions it fails for free; `mode=auto` then transcribes the audio at 3 credits per minute of video, where `language` means the spoken language. `GET /transcript/languages` (1 credit) lists the caption languages; an empty list means none."
capability: get-video-transcripts
docs: https://getyoutubetranscript.com/docs
mcp: get_youtube_transcript
cli: gyt transcript
api: GET /transcript
updated: 2026-12-30
---
