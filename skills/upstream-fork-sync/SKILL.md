---
name: upstream-fork-sync
description: Set up a recurring Cline automation that keeps a long-lived fork in sync with upstream — fetching upstream changes, rebasing local customizations on top, verifying the software still works, and force-pushing the fork branch only when verification passes. Built on `cline schedule` (local hub) or a scheduled GitHub Actions workflow. Use when the user asks to "keep a fork in sync", "rebase local changes on upstream nightly", "long-lived fork", or "automate upstream rebases". Trigger: /upstream-fork-sync:setup.
---

# Upstream Fork Sync (Cline)

Keep a long-lived fork current with upstream: fetch, rebase local customizations,
verify, and replace the working branch only when the software still works. The
"long-lived fork" pattern — local changes are preserved across upstream releases
instead of being re-derived.

## Prerequisites

- A local clone of the fork on the hub host, with `origin` = fork and `upstream`
  configured (`git remote add upstream <url>` if missing).
- Git credentials with **push access to the fork** (`gh auth status`, or SSH agent).
- Cline CLI + hub for the scheduled path.

If push access fails, inform the user and stop.

## Setup interview

1. **Fork repository** — `owner/repo` and the local clone path.
2. **Upstream remote** — defaults to the GitHub parent; confirm.
3. **Local changes** — plain-language description of the customizations to preserve
   (this guides conflict resolution).
4. **Verify command** — e.g. `make test`, `npm test`, `pytest`. If blank, the agent
   infers one from the build system.
5. **Schedule** — default nightly `0 3 * * *`. Confirm the hub host's timezone.
6. **Path** — A: local `cline schedule` (default) · B: scheduled GitHub Actions
   workflow (when no always-on host exists).

## Path A — `cline schedule` (recommended)

```bash
cline schedule create "Fork sync: owner/repo" \
  --cron "0 3 * * *" \
  --workspace /abs/path/to/fork/clone \
  --prompt "You are the upstream-fork-sync automation for this checkout (fork: {owner/repo}, upstream: {upstream-url}).

Local changes to preserve: {DESCRIPTION}.
Verify command: {VERIFY_CMD or 'infer from the build system'}.

Each run:
1. git fetch upstream && git status -sb — if the worktree is dirty, STOP and report.
2. If upstream has no new commits since the local branch's merge-base, report 'already current' and end (idempotent no-op).
3. Rebase the local branch onto upstream/default-branch. Resolve conflicts in favor of
   the local changes where their described intent applies; if a conflict cannot be
   resolved with confidence, ABORT the rebase (git rebase --abort), report the
   conflicting files, and end — leave the running version untouched.
4. Run the verify command. On failure: git rebase --abort if still rebasing; otherwise
   git reset --hard to the pre-run ref (record it first!). Report the failure. End.
5. On success: git push --force-with-lease origin <branch>. Never push to upstream.
6. Final report: upstream commits pulled, conflicts resolved, verify result, push status."
```

`--force-with-lease` (not `--force`) so an unexpected upstream-side push to the fork
fails safe instead of being clobbered.

## Path B — scheduled GitHub Actions

For forks without an always-on host: same prompt, run by
`cline --auto-approve true` in a `schedule:`-triggered workflow
(cron in UTC; checkout the fork with a token that can force-push). Use the
`cline-automation` skill's `references/github-actions.md` scheduled template.

## Confirm

> ✅ **Upstream Fork Sync** is running!
> - Schedule: {id / workflow} · Fork: {owner/repo} ← upstream: {url}
> - Verify: {command} · Cron: {schedule}
> - First run: `cline schedule trigger {id}` recommended while watching.

## Runtime behavior summary

Idempotent: a clean upstream is a no-op. Fail-safe: failed rebases/verifications leave
the running version untouched and report for human intervention. Force-push targets the
fork's working branch only — never upstream.

---
Adapted from the OpenHands `upstream-fork-sync` skill (MIT), rebuilt on `cline schedule` instead of the OpenHands automation backend.
