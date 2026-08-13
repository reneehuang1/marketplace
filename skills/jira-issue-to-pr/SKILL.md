---
name: jira-issue-to-pr
description: Set up a Cline automation that watches a Jira Cloud project for issues with a configurable label (default "create-pr") and has Cline create a GitHub pull request for each new issue — cloning the repo named in the ticket body, branching, implementing, opening the PR, and commenting "I'm on it" on the ticket. Built on `cline schedule` with the Jira MCP (or Jira REST API) and `gh`. Use for "Jira automation to create pull requests", "automatically create GitHub PRs from Jira tickets", or "Jira to GitHub PR workflow".
---

# Jira → GitHub PR (Cline)

A scheduled Cline agent polls Jira for open issues carrying a trigger label and, for each
new issue, implements the requested change and opens a GitHub PR. The target GitHub repo
is read from the ticket body — no repo parameter needed at deploy time.

## Prerequisites

| Requirement | Details |
|---|---|
| **Jira access** | Preferred: Atlassian MCP — `cline mcp install jira --transport http https://mcp.atlassian.com/v1/mcp/authv2`. Alternative: Jira API token (email + token from id.atlassian.com/manage-profile/security/api-tokens) exported as env vars and used via `curl` |
| **GitHub access** | `gh auth` on the hub host with a token that can push branches and open PRs (`repo`, `workflow` scopes) |
| **Jira label** | The trigger label (default `create-pr`) exists in the project |
| **Cline CLI + hub** | Scheduling runs through the hub |

Validate before continuing (see `references/setup.md` for token creation):

```bash
cline "Use the Jira MCP to list 3 recent issues"        # or: curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" "$JIRA_BASE_URL/rest/api/3/myself"
gh auth status
```

If either fails, inform the user and stop.

## Setup interview

1. **Jira base URL** (e.g. `https://acme.atlassian.net`) and **project key** (e.g. `ENG`).
2. **Trigger label** — default `create-pr`.
3. **Cron schedule** — default `*/15 * * * *` (each matching issue costs an agent run;
   don't go below 5 minutes).
4. **Max new issues per run** — default 3 (blast-radius cap).
5. **Review mode** — open PRs as drafts (recommended) or ready-for-review.

## Create the automation

Build the prompt from `templates/poll-prompt.md` (substitute project, label, caps), then:

```bash
cline schedule create "Jira issue → PR ({PROJECT})" \
  --cron "*/15 * * * *" \
  --workspace /path/to/workspace \
  --prompt "$(cat templates/poll-prompt.md)"
```

### How each run behaves (encoded in the prompt)

1. **First-run baseline** — on its very first execution the agent writes `first_run_at`
   into `.cline/automation-state/jira-issue-to-pr.json` and processes only issues whose
   Jira `updated` timestamp is newer (no backfill blast). An old issue that gets the
   label later IS picked up, because `updated` advances when the label is applied.
2. **Deduplicate** — processed issue keys persist in the state file; once dispatched, a
   key is never dispatched again (even if the label is removed and re-added).
3. **Cap** — at most `max_per_run` new issues per run; the rest wait for the next run.
4. **Dispatch** — for each new issue the agent extracts `owner/repo` from the ticket
   body, clones into a temp dir, creates branch `cline/<issue-key>`, implements the
   request, runs the repo's own checks, and opens a (draft) PR with `gh pr create`.
5. **Comment** — posts "I'm on it: <PR link>" (or a failure note) back on the Jira issue.
6. **Report** — ends with: issues found, dispatched, skipped, errors.

## Resetting state

Delete `.cline/automation-state/jira-issue-to-pr.json` in the workspace to reprocess
everything (the first run after deletion re-baselines). To change configuration, update
the prompt: `cline schedule delete <id>` and recreate.

## Known limitation (carried from the original design)

Jira's `updated` advances on ANY field change, so a pre-existing labeled issue can slip
past the baseline if edited for an unrelated reason before its first processing. The
fully precise signal is the changelog API (`GET /rest/api/3/issue/{key}/changelog`),
which the prompt can use at the cost of one extra call per candidate issue — enable it
in the prompt if the project reuses labels. Once dispatched, a key is permanently skipped.

## Confirm

> ✅ **Jira → GitHub PR** is running!
> - Schedule ID: {id} · Project: {project} · Label: {label} · Every: {cron}
> - Cap: {max}/run · PRs open as: {draft | ready}
> - Test: apply `{label}` to a small test issue and watch the next run.

## Files

- `templates/poll-prompt.md` — the scheduled-agent prompt (state, dedup, dispatch).
- `references/setup.md` — Jira token/MCP setup, GitHub scopes, JQL reference.

---
Adapted from the OpenHands `jira-issue-to-pr` skill (MIT), rebuilt on `cline schedule` + MCP/`gh` instead of the OpenHands automation backend and agent-server API.
