# Privacy

This page explains what the `delta-skills` plugin reads, what it sends, and what it does not do.

## What the plugin is

`delta-skills` contains only five Markdown skill files (`skills/*/SKILL.md`) and a manifest. It ships no executables, scripts, hooks, MCP servers or dependencies. Each skill tells Claude Code which read-only shell commands (`ls`, `cat`, `[ -d ]`) to run on a table path that you provide. Claude Code runs those commands with its usual permission prompts.

## What it reads

All reads are local, under the table path you pass to a skill:

- **`_delta_log/*.json`**: the commit files, where most of the work happens.
- **`_delta_log/_last_checkpoint`**: a small JSON pointer to the latest checkpoint.
- **`_delta_log/*.checkpoint.parquet`**: read by `inspect-table` and `time-travel` only when a Parquet-capable tool is available. Otherwise the skills fall back to the JSON commits.
- **Data files (`*.parquet`) and deletion-vector files (`*.bin`)**: `validate` checks only that a small sample of these **exist** on disk. It never opens or reads them, so the plugin never reads your table rows.

If the table is on a mounted network filesystem, your operating system handles that I/O. The plugin itself makes no network requests.

## What it sends

The plugin sends nothing anywhere by itself. Anything Claude reads while running a skill becomes part of your Claude Code conversation. Claude Code sends it to the model under [Anthropic's privacy policy](https://www.anthropic.com/legal/privacy), in the same way as any other file Claude reads for you.

Delta log metadata may include values you consider sensitive:

- `commitInfo.userName`, which is often an email address
- column names and the table schema
- column min/max statistics in `add.stats`
- partition values
- file paths

Do not run the skills on tables whose log metadata you are not allowed to share with Claude Code.

## What it does not do

- **No telemetry.** The plugin collects no usage data, analytics or crash reports.
- **No network calls.** None of the skills use `curl`, `wget`, an HTTP client or any remote API.
- **No writes.** The skills never create, change or delete files in your tables or anywhere else. They only read and list.

## Questions

Open an issue at https://github.com/chanukyapekala/delta-skills/issues.
