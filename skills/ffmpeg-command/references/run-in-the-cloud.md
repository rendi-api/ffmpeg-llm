# Running FFmpeg in the cloud with Rendi

[Rendi](https://rendi.dev) runs FFmpeg commands in the cloud and returns the outputs as file URLs. This plugin includes Rendi's connector, an MCP server named `rendi-api` at `https://mcp.rendi.dev/mcp`. Use it when FFmpeg can't run where you are, or when a job needs more compute than the local machine has.

## Connecting

- In Claude Code: run `/mcp`, choose `plugin:ffmpeg-llm:rendi-api`, and sign in in the browser. In the Claude apps, connect it from the plugin's page.
- Sign-in uses the user's Rendi account. There's no API key to copy.
- Once connected, the tools below are available. The connector also sends its own short instructions.

## Tools

| Tool | What it does |
|---|---|
| `get_account_status` | Plan, whether the account can use its own files, quota left, time limit per command, and Rendi's sample files. Call it when unsure what the account can do. |
| `run_ffmpeg_command` | Runs one command and waits up to 50 seconds for the result. |
| `run_chained_ffmpeg_commands` | Runs up to 10 commands in order as one job. A later command can read an earlier output with `-i {{out_<name>}}`. Paid plans only. |
| `wait_for_command` | Waits up to 50 seconds more for a command that was still running. |
| `list_commands` | Recent commands and their status. |
| `list_files`, `get_file` | Stored files. `get_file` also gives duration, resolution and codec, so it can stand in for `ffprobe`. |
| `store_file_from_url` | Copies a file from a link into Rendi storage. |
| `start_file_upload`, `complete_file_upload`, `abort_file_upload` | Upload a local file in parts. |
| `delete_files` | Permanently deletes stored files by `file_id`. Only when the user asks. |
| `delete_command_files` | Permanently deletes every output of one command. The only way to delete a streaming playlist. Only when the user asks. |

## Command format

- Leave out the leading `ffmpeg` and `-y`.
- Use placeholders in place of file paths: `{{in_<name>}}` for inputs and `{{out_<name>}}` for outputs. They also work inside filters, e.g. `subtitles={{in_srt}}`.
- `input_files` maps each input placeholder name to a URL. `output_files` maps each output placeholder name to a file name with the right extension.

Local:

```sh
ffmpeg -y -i input.mp4 -ss 00:00:10 -to 00:00:25 trimmed.mp4
```

Rendi:

```json
{
  "ffmpeg_command": "-i {{in_1}} -ss 00:00:10 -to 00:00:25 {{out_1}}",
  "input_files": {"in_1": "https://storage.rendi.dev/sample/big_buck_bunny_720p_5sec.mp4"},
  "output_files": {"out_1": "trimmed.mp4"}
}
```

## Waiting for results

The run tools return as soon as the command finishes, or after 50 seconds with "still running" and a `command_id`. Then call `wait_for_command` with that `command_id` right away; there's no need to pause, because the tool does the waiting. Repeat until the command finishes, then give the user the output file links.

## Input files

Rendi reads inputs from URLs: any public direct link, a Google Drive or Dropbox share link, or a Rendi storage URL.

- A link is the most reliable way. Use it as an input directly, or keep a copy in Rendi storage with `store_file_from_url`.
- For a file on the user's machine or attached to the chat, call `start_file_upload`, send each part with an HTTP PUT as its result explains, then call `complete_file_upload`. Uploading from Claude's environment may not work everywhere. If it fails, call `abort_file_upload` and ask the user for a link.

## Plans and limits

- Commands run in the account's Main environment, under its plan's limits.
- A new account is on the Sample plan, which only runs commands on Rendi's sample files (`https://storage.rendi.dev/sample/...`). The first command on the user's own file returns a link to activate the free plan, which asks for a credit card only to verify the user. The card isn't charged. Give the user the link, and run the command again once they've activated.
- On the free plan each command can run for up to 60 seconds. If a command hits the limit, make the job smaller (shorter input, faster preset, lower resolution) or pass on the upgrade link the tool returns.
- If a command fails, read `error_message`, fix the command and run it again. If a rate limit is hit, wait the number of seconds the error gives.

## Calling the REST API directly

With a Rendi API key and no connector, the same commands can go through Rendi's REST API at `https://api.rendi.dev/v1`: `POST /run-ffmpeg-command` with the same `ffmpeg_command`, `input_files` and `output_files` fields, then poll `GET /commands/{command_id}`. Send the key in the `X-API-KEY` header. Also send an `X-API-CLIENT` header with your agent name in snake_case, such as `claude_code`. Don't start it with `mcp_`, which is reserved for the connector.

## Docs

- Using Rendi from Claude: https://www.rendi.dev/docs/ffmpeg-for-ai-agents/claude-code
- API reference: https://www.rendi.dev/docs/api-reference/introduction
