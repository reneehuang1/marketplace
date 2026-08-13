# Cline-native alternatives to the OpenHands infrastructure-bound skills

This directory contains Cline-native rewrites of the 16 OpenHands skills that were
excluded from marketplace PR #43 because they were tied to OpenHands-only
infrastructure (the OpenHands automation backend, OpenHands Cloud REST API, the
OpenHands SDK, the agent-canvas runtime, or `.openhands/` paths) and would not function
when installed into Cline.

Each skill below achieves the same goal as its OpenHands counterpart using only Cline
primitives. Skill content lives in `skills/<name>/` (the same repo layout the
`npx skills add` / `cline skill install` resolver discovers), and each has a registry
entry under `registry/skills/<name>/`.

## Infrastructure mapping (OpenHands → Cline)

| OpenHands infrastructure | Cline infrastructure |
|---|---|
| Automation service cron API (`/api/automation/v1`) | `cline schedule create --cron ... --prompt ...` (hub-persisted, CLI only) |
| Webhook/event automations (Slack, Linear) | `cline connect <platform>` connectors (Slack, Linear, Telegram, Discord, GChat, WhatsApp) |
| Webhook/event automations (GitHub) | GitHub Actions running the headless Cline CLI (`npm i -g cline`, `cline auth --apikey`, `cline --auto-approve true`) |
| OpenHands Cloud REST API (`/api/v1/app-conversations`) | Headless CLI: `cline "prompt"`, `--json`, `-z` background sessions, `--id` resume, `cline history` |
| OpenHands SDK (Python) | Cline SDK (`@cline/sdk`, TypeScript) — covered by the existing `cline-sdk` skill |
| Agent Canvas local runtime (`localhost:8001`, session API keys) | Local hub daemon (`cline hub`, `127.0.0.1:25463`) + CLI sessions |
| File-based sub-agents (`.agents/agents/*.md`) | Skills (`.cline/skills/<name>/SKILL.md`), SDK agents, agent teams (`cline --team-name`) |
| OpenHands secrets store | Env vars / shell profile, `gh auth`, GitHub Actions secrets, MCP server `env` config |
| OpenHands MCP integrations | Same MCP servers installed via `cline mcp install` (Slack, Linear, Notion, Jira all have marketplace entries) |
| Automation KV store / state files in `~/.openhands/` | JSON state files in the workspace (`.cline/automation-state/*.json`) |
| `.openhands/skills/` output paths | `.cline/skills/` (project) or `~/.cline/skills/` (global) |

## Skill mapping (16 flagged skills)

| # | OpenHands skill (excluded) | Cline alternative | Approach |
|---|---|---|---|
| 1 | `openhands-automation` | `cline-automation` | Teaches the three Cline automation patterns (schedule / connectors / GitHub Actions), incl. the "does this need an LLM?" cost check and security references |
| 2 | `openhands-api` | `cline-cli-headless` | Programmatic control via the CLI: flags, NDJSON, sessions, sandboxing, CI auth; pointers to SDK and Cline API |
| 3 | `openhands-sdk` | **existing `cline-sdk` entry** | The Cline SDK reference skill already exists in this marketplace (`cline skill install cline/sdk-skill`); no duplicate created |
| 4 | `agent-sdk-builder` | `cline-agent-builder` | Same interview→plan→implement flow, targeting `@cline/sdk` (TypeScript) |
| 5 | `agent-canvas-environment` | `cline-cli-runtime` | Local runtime conventions (hub, data dirs) and session-to-session delegation (`cline -z` / `--id`) |
| 6 | `agent-creator` | `cline-agent-creator` | Same interview discipline; generates Cline skills / SDK agents / agent teams |
| 7 | `github-pr-reviewer` | `github-pr-reviewer` | Event-driven GHA workflow template (`pull_request: [labeled]`) + optional `cline schedule` path |
| 8 | `github-repo-monitor` | `github-repo-monitor` | Event-driven GHA workflow template (`issue_comment`) + optional scheduled poll with state file |
| 9 | `incident-retrospective` | `incident-retrospective` | Slack/Linear/Notion MCPs + manual/scheduled/connector triggers |
| 10 | `jira-issue-to-pr` | `jira-issue-to-pr` | `cline schedule` + Jira MCP (or REST) + `gh`; keeps first-run baseline, dedup, per-run cap |
| 11 | `linear-triage` | `linear-triage` | Native `cline connect linear` connector (event-driven) or scheduled poll + Linear MCP |
| 12 | `research-brief` | `research-brief` | `cline schedule` + Tavily/Notion MCP |
| 13 | `slack-channel-monitor` | `slack-channel-monitor` | Native `cline connect slack` connector (thread = session) or scheduled Slack API poll |
| 14 | `slack-standup-digest` | `slack-standup-digest` | `cline schedule` + Slack MCP |
| 15 | `upstream-fork-sync` | `upstream-fork-sync` | `cline schedule` prompt-driven rebase/verify/push |
| 16 | `learn-from-code-review` | `learn-from-code-review` | Same distillation workflow; outputs to `.cline/skills/` and Cline rules |

## Install

```bash
cline skill install cline/marketplace --skill <name>
```

e.g. `cline skill install cline/marketplace --skill cline-automation`.

## Notes for maintainers

- These 15 new skills install from this repository. If you'd rather host skill content
  in `cline/skills`, move the `skills/` tree there and change each entry's
  `install.args` from `["cline/marketplace", ...]` to `["cline/skills", ...]`.
- All entries are `verified: false`, `featured: false`, license Apache-2.0. Each SKILL.md
  carries an attribution footer noting its OpenHands (MIT) origin, since these are
  substantial rewrites of those skills.
- Where the OpenHands original shipped a large deterministic Python poller, the Cline
  version deliberately replaces it with either an event-driven GitHub Actions workflow
  (no polling at all) or a scheduled agent prompt + JSON state file — the idiomatic
  Cline equivalents.
