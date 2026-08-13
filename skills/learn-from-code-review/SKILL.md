---
name: learn-from-code-review
description: Distill code review feedback from GitHub PRs into reusable Cline skills and repository guidelines. Use when users ask to "learn from code reviews", "distill PR feedback", "improve coding standards", "extract learnings from reviews", or want to generate skills/guidelines from historical review comments. Trigger: /learn-from-code-review.
---

# Learn from Code Review (Cline)

Analyze code review comments from GitHub pull requests and distill them into reusable
**Cline skills** or repository rules that improve future code quality.

Review feedback holds institutional knowledge that gets buried across hundreds of PRs.
This skill extracts patterns and turns them into:

1. **Project skills** — `.cline/skills/<domain>/SKILL.md` for domain-specific patterns
   (load on demand, invocable via `/<domain>`).
2. **Repository rules** — `.cline/rules/<domain>.md` (or the repo's existing convention
   file: `.clinerules`, `AGENTS.md`, `CLAUDE.md`) for conventions that should always apply.

Prefer skills for pattern knowledge; use rules sparingly (they are always in context).

## Prerequisites

- `gh` CLI authenticated with repo access (`gh auth status`). If unavailable or
  unauthorized, inform the user and stop.

## Workflow

### 1. Identify the target repository

```bash
gh repo view --json nameWithOwner -q '.nameWithOwner'
```

Not in a repo? Ask the user which one to analyze.

### 2. Fetch review comments

```bash
# Merged PRs from the last 30 days (adjustable)
gh pr list --repo {owner}/{repo} --state merged --limit 50 --json number,title,mergedAt

# Per PR: line-level review comments
gh api repos/{owner}/{repo}/pulls/{n}/comments \
  --jq '.[] | {body: .body, path: .path, user: .user.login, created_at: .created_at}'

# Per PR: review-level summaries
gh api repos/{owner}/{repo}/pulls/{n}/reviews \
  --jq '.[] | select(.body != "") | {body: .body, user: .user.login, state: .state}'
```

### 3. Filter and categorize

Exclude: bot comments (dependabot, copilot, github-actions, `[bot]` logins), low-signal
replies ("LGTM", "+1", "thanks"), comments under 30 chars, CI/coverage auto-comments.

Categorize the rest: security · performance · style/conventions · architecture/design ·
error handling · testing · documentation.

### 4. Distill patterns

For each category with 3+ similar comments, identify the recurring issue, the pattern
reviewers consistently ask for, and concrete before/after snippets when available.

### 5. Generate output

If clear, actionable patterns emerge, generate focused skill files. If none emerge,
report that — producing no output is a valid outcome for repos with strong conventions.

Write skills in **Cline format** to `.cline/skills/<domain-name>/SKILL.md`:

```markdown
---
name: database-queries            # exactly matches the directory name
description: Database query patterns for this repository. Use when writing or reviewing DB access code.
---

# Database Query Guidelines

## Always use parameterized queries
[Pattern description with ❌/✅ examples from actual review comments]

## Connection pool management
[...]
```

Rules for generated skills: `name` = directory name; `description` says when it
triggers (Cline matches on it, max 1024 chars); cite source PRs (`#123`) inline so
patterns are auditable; real code snippets beat prose.

If the repo already has a convention file (`.clinerules/`, `AGENTS.md`, `CLAUDE.md`),
append only non-duplicative one-liners there — read it first.

### 6. Open a draft PR

```bash
git checkout -b cline/learn-from-reviews
git add .cline/ && git commit -m "chore: distill code review patterns into Cline skills"
gh pr create --draft --title "Learn from code reviews: distilled patterns" --body "..."
```

The PR body lists: PRs analyzed, comments processed, pattern categories found, and the
proposed files. Generated content is a draft — human review is essential.

## Defaults and limits

- Analyzes the past 30 days of merged PRs by default.
- Fewer than 10 merged PRs in range → warn about sample size, proceed anyway.
- No patterns → say so; suggest expanding the range or that conventions are already strong.
- 403/404 from the API → token lacks access; tell the user to check permissions.
- Run periodically (monthly/quarterly) — patterns evolve.

## Related

- For posting structured reviews, see the `github-pr-review` skill.
- For creating skills by hand, see the `skill-creator` skill (or `cline-agent-creator`).

---
Adapted from the OpenHands `learn-from-code-review` skill (MIT); outputs now target `.cline/skills/` and Cline rules instead of `.openhands/skills/`.
