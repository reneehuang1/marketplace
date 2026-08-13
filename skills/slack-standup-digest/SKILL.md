---
name: slack-standup-digest
description: Set up a recurring automation that generates an async standup digest from Slack channels — grouping updates by project, highlighting blockers and decisions, and posting to a target channel on a schedule. Built on `cline schedule` plus the Slack MCP server. Use when the user asks to "summarize Slack activity", "generate a standup digest", or "post daily Slack summaries". Trigger: /slack-standup-digest:setup.
---

# Slack Standup Digest (Cline)

A scheduled Cline agent that reads selected Slack channels and posts a standup digest —
no hosted automation backend, just `cline schedule` + the Slack MCP server.

## Prerequisites

1. **Cline CLI** with the hub available (scheduling starts it automatically).
2. **Slack MCP server** — install the official one:
   ```bash
   cline mcp install slack --transport http https://mcp.slack.com/mcp
   ```
   (or add it under `mcpServers` in `~/.cline/mcp.json` / project `.cline/mcp.json`;
   complete the OAuth flow when prompted).
3. Verify access before continuing — run one Cline task:
   `cline "Use the Slack MCP to list the 5 most recent messages in #general"` —
   if it fails, tell the user to fix the Slack MCP install first. Stop.

## Setup interview

Ask one at a time:

1. **Source channels** — which channels to scan (e.g. `#engineering`, `#frontend`).
2. **Target channel** — where the digest goes (e.g. `#standup`).
3. **Schedule** — default weekday mornings 9:00 → cron `0 9 * * 1-5`. Note: cron runs in
   the hub host's local timezone — confirm the host TZ or convert.
4. **Auto-post or draft** — post directly, or write the digest to a file / DM for review first.
5. **Grouping** — default: by project/channel with sections for shipped work, active
   work, blockers, and decisions.

## Create the automation

```bash
cline schedule create "Slack standup digest" \
  --cron "0 9 * * 1-5" \
  --workspace /path/to/workspace \
  --prompt "<digest prompt built below>"
```

Build the prompt with the interview answers. Template:

```
Generate the async standup digest.

1. Using the Slack MCP, read messages from these channels: {SOURCE_CHANNELS}.
   Lookback: since the previous workday (on Mondays, since Friday 09:00).
2. Group updates by {project/channel}, with sections:
   ✅ Shipped · 🚧 In progress · ⛔ Blockers · 📌 Decisions · ❓ Unanswered questions.
3. Keep each item to one line with the author's display name and a message permalink.
4. {AUTO-POST: Post the digest to {TARGET_CHANNEL} with the Slack MCP. |
   DRAFT: Write the digest to standup-digest-<date>.md in this workspace and stop —
   a human will review and post it.}
5. Final report: channels scanned, message counts, digest location/link.
```

## Verify and confirm

- `cline schedule trigger <id>` to run once immediately and inspect the result.
- `cline schedule executions <id>` shows status, duration, tokens, and cost per run.

> ✅ **Slack Standup Digest** is running!
> - Schedule ID: {id} · Sources: {channels} → Target: {target}
> - Schedule: {cron description} · Mode: {auto-post | draft}

## Troubleshooting

| Symptom | Fix |
|---|---|
| Slack tools missing in the run | Slack MCP not enabled for the CLI — check `cline config mcp` |
| Digest empty | Lookback window wrong (weekend) or wrong channel IDs — test the MCP query manually |
| Posting fails | Slack MCP OAuth expired — re-auth the server |
| Didn't run overnight | Hub host was asleep/off — schedules only fire while the hub runs |

---
Adapted from the OpenHands `slack-standup-digest` skill (MIT), rebuilt on `cline schedule` + Slack MCP instead of the OpenHands automation backend.
