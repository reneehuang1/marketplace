---
name: incident-retrospective
description: Draft incident retrospectives with Cline — gathering incident-channel messages from Slack, linked tickets and follow-ups from Linear, and publishing a retro draft to Notion with timeline, impact, root-cause hypotheses, and action items. Runs manually (slash command), on a `cline schedule`, or triggered via connectors. Use when the user asks to "draft an incident retro", "write a postmortem from Slack", or "automate retrospective drafts". Trigger: /incident-retrospective:setup.
---

# Incident Retrospective Drafter (Cline)

Draft incident retrospectives by pulling data from Slack, Linear, and Notion via MCP.

## Prerequisites — three MCP servers

```bash
cline mcp install slack  --transport http https://mcp.slack.com/mcp
cline mcp install linear --transport http https://mcp.linear.app/mcp
cline mcp install notion --transport http https://mcp.notion.com/mcp
```

Verify each before proceeding (run a tiny task per server):

```
cline "Use the Slack MCP to list the 3 most recent messages in #general"
cline "Use the Linear MCP to list 3 recent issues"
cline "Use the Notion MCP to search for a page or database named 'retro'"
```

If any fails, tell the user which integration needs installing/authorizing first. Stop.

## Setup interview

Ask one at a time:

1. **Incident identification** — Slack channel naming convention (`#inc-*`), a Linear
   label, or fully manual ("I tell you which incident")?
2. **Slack channels** — where incident chatter lives (`#incidents`, `#inc-*` pattern).
3. **Linear teams** — where follow-up tickets get filed.
4. **Retro template** — default sections: Timeline, Impact, Root Cause Hypotheses,
   Action Items, Lessons Learned. Confirm or customize.
5. **Notion destination** — which database/page receives drafts.
6. **Trigger** — manual (run on demand), scheduled sweep (daily/weekly check for
   recently resolved incidents), or event-ish (Linear connector fires when an
   incident label/status changes).

## Build the retro prompt

Use `templates/retro-prompt.md`, substituting the interview answers. The prompt tells
the agent to: identify the incident window, pull the Slack timeline, collect linked
Linear tickets, draft the sections, mark uncertain claims as *hypotheses*, and create
the draft in the Notion destination with `(DRAFT)` in the title.

## Choose the trigger

**Manual (start here)** — invoke the skill in any Cline session, or headless:

```bash
cline "Draft the retrospective for incident INC-2026-041 using the retro prompt in .cline/prompts/incident-retro.md"
```

**Scheduled sweep** — for teams that want retros drafted without asking:

```bash
cline schedule create "Incident retro sweep" --cron "0 10 * * MON-FRI" \
  --workspace /path/to/workspace --prompt "<retro prompt + 'find incidents resolved since the last run'>"
```

**Event-ish** — if Linear marks incidents with a label, the Linear connector
(`cline connect linear --api-key ... --signing-secret ... --base-url ...`) can start a
session when the incident issue updates; the workspace rules hold the retro instructions.

## Confirm

> ✅ **Incident Retrospective Drafter** is configured!
> - Trigger: {manual / schedule id / Linear connector}
> - Sources: Slack {channels}, Linear {teams} → Notion {destination}
> - Template: {sections}

## Guardrails

- Retros are blameless: the prompt must require neutral, fact-based language and label
  unverified root causes as hypotheses.
- Always draft, never auto-publish final — a human reviews the Notion draft.
- Incident channels can contain secrets (tokens pasted in a hurry): the prompt must tell
  the agent to redact credentials from quoted messages.

## Files

- `templates/retro-prompt.md` — parameterized retrospective prompt.

---
Adapted from the OpenHands `incident-retrospective` skill (MIT), rebuilt on Cline MCP integrations + `cline schedule`/connectors instead of the OpenHands automation backend.
