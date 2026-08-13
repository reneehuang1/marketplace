---
name: research-brief
description: Set up a recurring Cline automation that researches a topic on the web and publishes a brief to Notion — executive summary, key findings, implications, recommended actions, and cited sources. Built on `cline schedule` plus a research MCP (Tavily) and the Notion MCP. Use when the user asks to "write a recurring research brief", "track competitors weekly", or "publish research to Notion on a schedule". Trigger: /research-brief:setup.
---

# Research Brief Writer (Cline)

A scheduled Cline agent that researches a topic and publishes a brief to Notion.

## Prerequisites — two integrations

**Notion MCP** (publishes the brief):

```bash
cline mcp install notion --transport http https://mcp.notion.com/mcp
```

**Web research** — either:

```bash
# Option 1: Tavily MCP (needs TAVILY_API_KEY from tavily.com)
cline mcp install tavily -- npx -y tavily-mcp@latest
# set TAVILY_API_KEY in the server's env in ~/.cline/mcp.json

# Option 2: no MCP at all — Cline's built-in web fetch handles light research
```

Verify both before continuing: `cline "Use the Tavily MCP to search for 'AI code review
tools'"` and `cline "Use the Notion MCP to find a page named research"`. If a check
fails, tell the user which integration to fix. Stop.

## Setup interview

Ask one at a time:

1. **Topic** — what to research (e.g. "AI code review tools", "competitor pricing").
2. **Keywords and competitors** — specific terms, companies, products to track.
3. **Source quality rules** — prefer official docs/academic, exclude content farms, etc.
4. **Cadence** — daily `0 8 * * 1-5`, weekly `0 9 * * 1`, or bi-weekly `0 9 1,15 * *`.
   Cron uses the hub host's timezone — confirm the host TZ.
5. **Notion destination** — database or page for the briefs.
6. **Citation style** — inline links, footnotes, or a references section.
7. **Structure** — default: Executive Summary · Key Findings · Implications ·
   Recommended Actions · Sources.
8. **Publish mode** — auto-publish as a dated draft page, or write locally for review first.

## Create the automation

```bash
cline schedule create "Research brief: {topic}" \
  --cron "{schedule}" \
  --workspace /path/to/workspace \
  --prompt "<research prompt built below>"
```

Prompt template:

```
Write this {cadence}'s research brief on: {TOPIC}.

1. Research with the Tavily MCP (or built-in web fetch): track {KEYWORDS/COMPETITORS}.
   Source rules: {SOURCE_QUALITY}. Prefer items published since the previous brief —
   keep the last run date in .cline/automation-state/research-brief.json and update it.
2. Structure the brief: {SECTIONS}. Citation style: {CITATION_STYLE}.
   Every claim links to a real source you actually fetched — no invented citations.
3. {AUTO: Create the brief in Notion at {DESTINATION}, titled "<Topic> Brief — <date> (DRAFT)". |
   DRAFT: Write it to briefs/<date>.md in this workspace.}
4. Final report: sources consulted, brief location/link, notable changes vs last brief.
```

## Verify and confirm

`cline schedule trigger <id>` for a dry run; review the produced brief for citation
quality before letting it auto-publish. `cline schedule executions <id>` tracks cost.

> ✅ **Research Brief Writer** is running!
> - Schedule ID: {id} · Topic: {topic} · Cadence: {cron description}
> - Destination: {Notion destination} · Mode: {auto-draft | local draft}

## Troubleshooting

| Symptom | Fix |
|---|---|
| No search results | Tavily key missing/invalid — check the server env in `~/.cline/mcp.json` |
| Notion write fails | OAuth expired or destination not shared with the integration |
| Duplicate coverage each run | State file lost — keep `.cline/automation-state/` persistent |
| Thin briefs | Broaden keywords; switch from built-in fetch to Tavily MCP |

---
Adapted from the OpenHands `research-brief` skill (MIT), rebuilt on `cline schedule` + MCP instead of the OpenHands automation backend.
