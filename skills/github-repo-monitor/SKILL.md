---
name: github-repo-monitor
description: Set up monitoring of a GitHub repository so Cline responds when a configurable trigger phrase (default "@cline") appears in an issue or PR comment — acknowledging the comment, investigating with full repo context, and posting results back. Built on GitHub Actions running headless Cline (event-driven, recommended) or a local `cline schedule` poll. Use for "watch GitHub for mentions", "respond to @cline comments", "trigger Cline from a GitHub comment". Trigger: /github-repo-monitor:setup.
---

# GitHub Repository Monitor (Cline)

Watch a repository and dispatch Cline whenever a **trigger phrase** (default `@cline`)
appears in an issue or PR comment: post an acknowledgement, run an agent with the full
issue/PR context, and post the agent's findings back to the thread.

| Path | How it triggers | Runs where | Best for |
|---|---|---|---|
| **A. GitHub Actions** (recommended) | `issue_comment: [created]` event | GitHub-hosted runner | Any repo with Actions |
| **B. `cline schedule`** | cron poll of the GitHub API | Machine running the Cline hub | Self-hosted / no Actions |

Path A is strictly better where available: zero polling, per-comment fan-out, no
always-on host.

## Prerequisites

- Path A: provider API key as a repo secret (e.g. `OPENROUTER_API_KEY` /
  `ANTHROPIC_API_KEY`); the workflow's built-in `GITHUB_TOKEN` reads and comments.
- Path B: `gh auth` on the host, token with issue/PR read + comment write.
- Validate: `gh auth status || gh api user --jq .login`. If invalid, inform the user and stop.

## Setup interview

1. **Repository** — `owner/repo`. Validate with `gh repo view`.
2. **Trigger phrase** — Enter for default `@cline`.
3. **Event types** — issues only, or issues + PR conversations (Path A template handles both).
4. **Allowed GitHub logins** — comma-separated allowlist (strongly recommended; empty = anyone).
5. **Path** — A or B. If B: cron schedule (default `*/5 * * * *`; warn about LLM cost
   per Rule 0 in the `cline-automation` skill — every poll with new matches starts agent runs).

## Path A — GitHub Actions

Install `templates/cline-repo-monitor.yml` as `.github/workflows/cline-repo-monitor.yml`
in the target repo, substituting `{{TRIGGER_PHRASE}}` and `{{ALLOWED_LOGINS}}`.
The workflow:

1. Filters the comment: contains the trigger phrase (case-insensitive), author is
   allowlisted, author is not a bot (loop prevention).
2. Acknowledges with a 👀 reaction and a "Cline is on it" comment.
3. Runs `cline --auto-approve true --json` with the issue/PR title, body, labels, and
   recent comments as context (fetched via `gh`), plus repo checkout for code questions.
4. Posts the agent's final response (parsed from the NDJSON stream) as a comment.

Follow-up comments in the same thread that contain the trigger phrase trigger new runs;
the prompt includes the thread history, so the agent continues with context.

## Path B — local cron via `cline schedule`

```bash
cline schedule create "Repo monitor: owner/repo" \
  --cron "*/5 * * * *" \
  --workspace /abs/path/to/local/clone \
  --prompt "$(cat templates/schedule-prompt.md)"   # substitute REPO, TRIGGER_PHRASE, ALLOWED_LOGINS
```

The scheduled agent polls `gh api repos/{owner}/{repo}/issues/comments?since=<last_poll>`,
skips processed comment IDs stored in `.cline/automation-state/github-repo-monitor.json`,
ignores bot logins and non-allowlisted authors, gathers issue/PR context for each new
trigger comment, answers it, and replies with `gh issue comment`. A 10-second overlap
window on `last_poll` prevents boundary misses.

Smoke-test: Path A — comment the trigger phrase on a test issue. Path B —
`cline schedule trigger <id>` after posting a test comment.

## Confirm

> ✅ **Cline Repository Monitor** is running!
> - Path: {A workflow / B schedule id} · Repository: {owner/repo}
> - Trigger phrase: {phrase} · Allowed logins: {list}
> - Post a comment containing {phrase} from an allowed account to test.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No response to comments | Author not allowlisted / phrase mismatch | Check workflow filter or state prompt |
| Bot answering itself | Missing `[bot]` guard | Re-check the author filter |
| `cline auth` failure | Missing repo secret | Settings → Secrets → Actions |
| Path B duplicate replies | State file deleted | Keep `.cline/automation-state/` persistent |
| 403 commenting | Token lacks write | Path A: set `issues: write` / `pull-requests: write` |

## Files

- `templates/cline-repo-monitor.yml` — Path A workflow.
- `templates/schedule-prompt.md` — Path B scheduled-agent prompt with state handling.

---
Adapted from the OpenHands `github-repo-monitor` skill (MIT), rebuilt on GitHub Actions + headless Cline instead of the OpenHands automation backend.
