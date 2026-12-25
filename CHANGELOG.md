# Changelog

## [0.2.0] - 2026-12-20

- Optional cloud connector (`Rendi`, `https://mcp.rendi.dev/mcp`) for running FFmpeg when it isn't installed locally or the job needs more compute. Sign-in is with a Rendi account, with no API key.
- Skill, `/ffmpeg` command and `ffmpeg-expert` agent: when the user wants the result, run the command locally, or in the cloud when FFmpeg can't run here. The details for the cloud are in `skills/ffmpeg-command/references/run-in-the-cloud.md`.
- README: the optional cloud section, and what gets sent where.
- `plugin.json`: documentation, support, privacy policy and terms links for the directory listing.

## [0.1.0] - 2026-04-25

- Initial scaffold: plugin manifest, placeholder skill, command, and agent.
