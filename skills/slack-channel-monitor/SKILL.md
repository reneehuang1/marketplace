---
name: slack-channel-monitor
description: Set up monitoring of Slack channels so Cline responds when triggered — via the native Cline Slack connector (each Slack thread maps to a Cline session; recommended) or a `cline schedule` cron poll of the Slack Web API. Use when the user asks to "monitor a Slack channel", "create a Slack bot that responds to mentions", "trigger Cline from Slack", or "respond to @cline in Slack". Trigger: /slack-channel-monitor:setup.
---

# Slack Channel Monitor (Cline)

Watch Slack channels and dispatch Cline when triggered. Prefer **Path A** — it is
Cline's native integration, not a bolt-on poller.

| Path | How it triggers | State | Best for |
|---|---|---|---|
| **A. Slack connector** (recommended) | Slack events pushed to the connector (webhook or socket mode) | Each Slack thread = a persistent Cline session | Interactive "ask Cline in Slack" |
| **B. `cline schedule` poll** | cron scan of `conversations.history` | State file in workspace | Air-gapped/no-public-URL setups |

## Path A — native Slack connector

### Credentials

Create a Slack app (api.slack.com/apps) with a **bot token** (`xoxb-…`) and scopes:
`channels:history`, `channels:read`, `groups:read`, `chat:write`, `reactions:write`,
`app_mentions:read`. Then either:

- **Socket mode** (no public URL needed — easiest): enable Socket Mode, create an
  **app-level token** (`xapp-…`) with `connections:write`.
- **Webhook mode**: set a public base URL (e.g. via ngrok or a real host) and copy the
  app's **signing secret**.

Validate before proceeding:

```bash
curl -s https://slack.com/api/auth.test -H "Authorization: Bearer $SLACK_BOT_TOKEN" \
  | python3 -c "import json,sys; d=json.load(sys.stdin); print('ok' if d.get('ok') else d.get('error'))"
```

If not `ok`, inform the user and stop.

### Start the connector

```bash
# Socket mode
cline connect slack --bot-token "$SLACK_BOT_TOKEN" --app-token "$SLACK_APP_TOKEN"

# Webhook mode
cline connect slack --bot-token "$SLACK_BOT_TOKEN" --signing-secret "$SLACK_SIGNING_SECRET" --base-url https://<public-host>
```

The connector runs on the local hub (`cline hub start` if it isn't running). Each Slack
thread maps to its own Cline session, so follow-up replies in a thread continue the same
agent conversation with full context — no state files to manage.

### Behavior configuration

- **Where it works**: set the workspace per conversation from Slack, or pass
  `--cwd /path/to/repo` when starting the connector.
- **Access control (do this)**: restrict who can talk to the bot with `--allowed-user-id`
  or a `--hook-command` that receives the sender via stdin and returns
  `{"action": "allow"}` / `{"action": "deny", "message": "reason"}`. Without it, anyone
  who finds the bot can run tasks on your machine.
- **Behavior**: the agent answering Slack messages loads the workspace's rules and
  skills — drop a `.cline/rules/slack-bot.md` (or a skill) in the workspace defining the
  bot's role, tone, and boundaries.

## Path B — `cline schedule` polling

Only when the connector can't run (no hub host, no Slack app permissions). Create a
scheduled agent that scans channels with the Slack Web API:

```bash
cline schedule create "Slack monitor" --cron "* * * * *" \
  --workspace /path/to/workspace \
  --prompt "$(cat templates/poll-prompt.md)"   # substitute CHANNEL_IDS + TRIGGER_PHRASE
```

The prompt has the agent: resolve `SLACK_BOT_TOKEN`, call `conversations.history` for
each channel since `last_poll`, react 👀 to new trigger messages, answer them with
thread context, reply via `chat.postMessage` with `thread_ts`, and persist
`processed_ts` + `last_poll` in `.cline/automation-state/slack-monitor.json`.
Rate-limit note: one `conversations.history` per channel per run; keep ≤10 channels and
≥1-minute cron. Polls cost tokens even when idle — per Rule 0, prefer Path A.

## Setup interview

1. Channels to monitor (names or IDs — resolve names via `conversations.list`).
2. Trigger: any message to the bot (Path A) / trigger phrase like `@cline` (Path B).
3. Who may trigger it (allowlist).
4. Workspace the agent should operate in.
5. Path A or B.

## Confirm

> ✅ **Slack monitor** is running!
> - Path: {A connector / B schedule id} · Channels: {list} · Trigger: {mention/phrase}
> - Allowed users: {list or "anyone"} · Workspace: {path}
> - Test: post the trigger in a monitored channel.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Bot never responds | Connector down / token invalid | `cline hub start`; re-run `auth.test` |
| `not_in_channel` | Bot not invited | `/invite @YourBot` in the channel |
| `missing_scope` | Token lacks scopes | Reinstall the Slack app with the scopes above |
| Anyone can use it | No access control | Add `--allowed-user-id` / `--hook-command` |
| Path B duplicates | State file wiped | Keep `.cline/automation-state/` persistent |

## Files

- `templates/poll-prompt.md` — Path B scheduled-agent prompt.

---
Adapted from the OpenHands `slack-channel-monitor` skill (MIT), rebuilt on Cline's Slack connector / `cline schedule` instead of the OpenHands automation backend.
