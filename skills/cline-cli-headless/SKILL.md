---
name: cline-cli-headless
description: Reference for driving Cline programmatically instead of a cloud REST API. Use when you need to run Cline from scripts or CI, start background/parallel Cline sessions for fresh-context or delegated work, parse Cline output as JSON, resume sessions, or configure the headless CLI (flags, env vars, command permissions). Covers the `cline` CLI, the hub, and when to use the Cline SDK or Cline API instead.
---

# Cline Headless & Scripting Reference

Cline's programmatic surface is the **CLI** (`npm i -g cline`), not a cloud REST API.
Everything below works locally, in CI, and in containers with no hosted backend.

## When to use which surface

| Need | Surface |
|---|---|
| Run tasks from scripts/CI, pipe output | Headless CLI (`cline "..."`, `--json`) |
| Background or parallel agent sessions | CLI hub sessions (`cline -z`, `--id`) |
| Embed an agent loop in your own app | Cline SDK (`npm install @cline/sdk`) — see the `cline-sdk` skill |
| Raw chat completions without tools/agent loop | Cline API (`POST /chat/completions`, OpenAI-compatible) — see https://docs.cline.bot/api |

## Headless basics

```bash
cline "refactor this module to use async/await"     # run one task and exit (act mode)
cline -p "design the migration plan"                # plan mode instead
cat error.log | cline "find the root cause"         # stdin is piped into the prompt
git diff | cline "review these changes"             # classic CI pattern
```

Headless activates automatically when stdin is piped, stdout is redirected, or `--json`
is passed. Prompt runs default to **act mode with auto-approve enabled** — pass
`--auto-approve false` to require approvals, or keep autonomy but bound it with
`CLINE_COMMAND_PERMISSIONS` (below).

## Flags that matter in automation

| Flag | Purpose |
|---|---|
| `--auto-approve <bool>` | unattended execution (default `true` for prompt runs) |
| `-t, --timeout <s>` | hard task timeout in seconds (0 = none) |
| `--retries <n>` | consecutive mistakes before halting |
| `-m, --model <id>` / `-P, --provider <id>` | per-run model/provider override |
| `-k, --key <key>` | per-run API key override |
| `-c, --cwd <path>` | working directory |
| `-s, --system <prompt>` | replace the system prompt |
| `--config <dir>` / `--data-dir <dir>` | isolated config/state (great for parallel runners) |
| `--json` | NDJSON event stream on stdout |
| `--id <session-id>` | resume an existing session |
| `-z, --zen` | run in the background hub (detached) |
| `--thinking <level>` | none\|low\|medium\|high\|xhigh |

## JSON output

`--json` emits one JSON message per line; each has `type` (`say`/`ask`/`agent_event`),
`text`, `ts`, and subtype fields. Extract the final result text the same way the official
samples do:

```bash
cline --auto-approve true --json "$PROMPT" \
  | jq -r 'select(.type == "agent_event" and .event.type == "done") | .event.text' \
  | sed 's/\\n/\n/g'
```

Chain tasks with pipes: `git diff | cline "explain" | cline "write a commit message"`.

## Sessions: background, parallel, resumed

This is the delegation pattern that replaces "start a cloud conversation":

```bash
# Fire off a detached background session on the local hub
cline -z "Migrate the test suite to vitest in workspace /srv/app"

# List sessions and pick up the id
cline history            # or: cline h

# Resume / inspect a session by id (attach more instructions, or check status)
cline --id <session-id> "Also update the CI config"
```

* Every session gets its own context window — use separate sessions for fresh-context
  or parallel work instead of overloading one conversation.
* Isolate parallel runners with `--data-dir /tmp/cline-worker-1` so they don't share
  state. Config (providers, rules, skills) comes from `--config` (default
  `~/.cline/data/settings`).
* Sessions persist in `~/.cline/data/sessions/` (SQLite) — `cline history` lists them.

## Sandboxing execution

```bash
export CLINE_COMMAND_PERMISSIONS='{"allow": ["npm *", "git *"], "deny": ["rm -rf *", "sudo *"]}'
```

Only `allow` matches run; `deny` always wins; shell redirects (`>`, `>>`, `<`) are blocked
unless `"allowRedirects": true`. In CI also prefer minimal job permissions over broad tokens.

## Environment variables

| Variable | Purpose |
|---|---|
| `CLINE_DATA_DIR` | replace `~/.cline/data/` (config + state root) |
| `CLINE_HUB_ADDRESS` | hub listen address (default `127.0.0.1:25463`) |
| `CLINE_SESSION_BACKEND_MODE` | `local`, `hub`, `remote`, `auto` |
| `CLINE_HOOKS_DIR` | extra hooks directory |
| `CLINE_COMMAND_PERMISSIONS` | JSON command policy (above) |
| `CLINE_SANDBOX` / `CLINE_SANDBOX_DATA_DIR` | sandbox mode + its storage |

## Filesystem map

```
~/.cline/
  data/
    settings/providers.json   # provider keys & models (written by `cline auth`)
    rules/                    # global rules          skills/   # global skills
    teams/                    # agent team state      sessions/ # session DB
    logs/hub-daemon.log       # hub logs              plugins/  # installed plugins
<project>/.cline/
  rules/  skills/  hooks/  plugins/  mcp.json  agents.yaml
```

## Non-interactive auth (CI)

```bash
cline auth --provider anthropic --apikey "$ANTHROPIC_API_KEY" --modelid claude-sonnet-4-6
cline doctor      # verify the setup
```

## Operational guardrails

* Always set `--timeout` in unattended runs; pair it with the CI job's own timeout.
* Use `--retries` to cap mistake loops (token burn) in long runs.
* Write prompts that end with an explicit, machine-checkable final report.
* `cline update` keeps the CLI current; pin versions in CI if reproducibility matters.

---
Adapted from the OpenHands `openhands-api` skill (MIT), rewritten for Cline's CLI/SDK surface.

