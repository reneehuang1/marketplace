---
name: github-pr-reviewer
description: Set up automated AI review of GitHub pull requests when a configurable trigger label is applied, using Cline running headless in GitHub Actions (event-driven, recommended) or as a local `cline schedule` cron job. Posts the review as a PR comment. Use when the user asks to "auto-review PRs with Cline", "set up AI code review on a label", or mentions a PR reviewer bot. Trigger: /github-pr-reviewer:setup.
---

# GitHub PR Reviewer (Cline)

Review pull requests automatically when a trigger label (default: `cline-review`) is
applied. Two deployment paths — prefer **Path A**:

| Path | How it triggers | Runs where | Best for |
|---|---|---|---|
| **A. GitHub Actions** (recommended) | `pull_request: [labeled]` event — no polling | GitHub-hosted runner | Any repo with Actions enabled |
| **B. `cline schedule`** | cron poll of `gh` for labeled PRs | A machine running the Cline hub | Self-hosted / no Actions minutes |

## Prerequisites

- Cline CLI installable on the runner (`npm install -g cline`, needs Node 22).
- A provider API key stored as a repo secret, e.g. `ANTHROPIC_API_KEY` (any provider
  `cline auth` supports: `cline`, `anthropic`, `openai`, `openrouter`, ...).
- Path A: nothing else — the workflow's `GITHUB_TOKEN` posts comments.
- Path B: `gh auth` on the host with a token that can read PRs and write comments.

Verify GitHub access (either path):

```bash
gh auth status || gh api user --jq .login
```

If missing/invalid, inform the user and stop.

## Setup interview

Ask one at a time:

1. **Repository** — `owner/repo`. Validate: `gh repo view owner/repo --json nameWithOwner`.
2. **Trigger label** — Enter for default `cline-review`. If it doesn't exist yet, create it:
   `gh label create cline-review --description "Request an AI review from Cline" --color 7B68EE`
3. **Review tone** — 1 Thorough (default) / 2 Concise / 3 Friendly / custom text.
4. **Path** — A (Actions) or B (local schedule). If B: cron schedule (default `*/10 * * * *`).

## Path A — GitHub Actions (event-driven)

Write `templates/cline-pr-review.yml` into the target repo as
`.github/workflows/cline-pr-review.yml`, substituting `TRIGGER_LABEL` and the chosen
tone into the prompt. Tell the user to add the provider key as a repo secret (optionally
inside a `cline-actions` environment), then commit and push.

Behavior: each `labeled` event starts exactly one run — dedup is structural (re-applying
the label requests another review). `concurrency:` collapses rapid label flapping to the
latest run. The job posts an acknowledgement comment, reviews the diff with full repo
context, and posts one final review comment. `CLINE_COMMAND_PERMISSIONS` limits the
agent to `gh`/`git` read commands plus commenting; the job's `permissions:` block grants
no push access.

## Path B — local cron via `cline schedule`

Create a scheduled agent that polls for label events and keeps its own state:

```bash
cline schedule create "PR reviewer: owner/repo" \
  --cron "*/10 * * * *" \
  --workspace /abs/path/to/local/clone \
  --prompt "$(cat templates/schedule-prompt.md)"   # substitute REPO, TRIGGER_LABEL, TONE first
```

The prompt instructs the agent to: list open PRs with the trigger label, find each PR's
latest `labeled` event (`gh api repos/{owner}/{repo}/issues/{n}/events`), skip events
already recorded in `.cline/automation-state/github-pr-reviewer.json`, review the exact
current head SHA (suppress stale results if the head moved), and post the review with
`gh pr comment`. State persists between runs in that JSON file.

Smoke-test either path before walking away: apply the label to a test PR (Path A), or
`cline schedule trigger <id>` (Path B).

## Confirm

> ✅ **Cline PR Reviewer** is running!
> - Path: {A: GitHub Actions workflow / B: cline schedule id}
> - Repository: {owner/repo} · Trigger label: {label} · Tone: {tone}
> - Apply the `{label}` label to a PR to queue a review. Remove and re-apply to re-request.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Nothing runs on label | Label name mismatch / workflow not on default branch | Re-check `TRIGGER_LABEL`; workflows only run from the default branch |
| `cline auth` fails in CI | Secret missing or wrong name | Repo Settings → Secrets → Actions |
| Review never posts | Job lacks `pull-requests: write` | Fix the `permissions:` block |
| Duplicate reviews | Label flapping | `concurrency:` block already handles; re-apply label deliberately |
| Path B stops after reboot | Hub not running | `cline hub start`; schedules persist and resume |

## Files

- `templates/cline-pr-review.yml` — the Path A workflow (event-driven).
- `templates/schedule-prompt.md` — the Path B scheduled-agent prompt with state handling.

---
Adapted from the OpenHands `github-pr-reviewer` skill (MIT), rebuilt on GitHub Actions + headless Cline instead of the OpenHands automation backend.
