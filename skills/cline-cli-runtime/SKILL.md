---
name: cline-cli-runtime
description: Work effectively inside a local Cline CLI runtime — the hub daemon, config and data directories, headless/background sessions, safe workspace hygiene, and delegating work to a new local Cline session with `cline -z` and `cline --id`. Use when running inside or alongside a local Cline CLI setup, when the user asks to inspect local sessions, or to delegate work to another local session.
---

# Cline CLI Runtime Environment

Use this skill when running inside or alongside a local Cline CLI stack: inspecting the
local hub, creating or monitoring sessions, or delegating work to another session.

## Core rules

- The local runtime is the **hub daemon** (`cline hub`), default address
  `127.0.0.1:25463` (override with `CLINE_HUB_ADDRESS`). It starts automatically when a
  schedule, connector, or background session needs it.
- Config lives in `~/.cline/data/` (`settings/providers.json`, `rules/`, `skills/`,
  `sessions/`, `logs/hub-daemon.log`). The whole tree moves with `CLINE_DATA_DIR` or
  per-run with `--data-dir` / `--config`.
- Never print API keys or session credentials. Reference env vars; don't echo them.
- Before mutating a repository, run `git status -sb`. If the worktree has unrelated
  changes, use a separate worktree or clone (`git worktree add ../iso-<task> -b <branch>`).
- When delegating, write a **self-contained prompt** — the new session does not inherit
  the current chat context.

## Verify the runtime

```bash
cline doctor                 # config, auth, and environment health
cline config                 # current provider/model
tail -f ~/.cline/data/logs/hub-daemon.log   # hub activity
```

## Delegate to a new local session

The equivalent of "start a new conversation on the local backend" is a detached hub
session:

```bash
cline -z --cwd /abs/path/to/worktree \
  "Self-contained task prompt (see checklist below)"
```

- `-z/--zen` runs the session in the background hub; the terminal returns immediately.
- Give each delegation its own clean workspace (worktree/clone) so sessions never fight
  over the same files.
- To run several delegations in parallel, isolate state:
  `cline -z --data-dir /tmp/cline-w1 "..."`, `cline -z --data-dir /tmp/cline-w2 "..."`.

### Monitor a delegated session

```bash
cline history                       # list sessions, find the id
cline --id <session-id> --json ""   # attach non-interactively to inspect progress
cline --id <session-id> "status?"   # steer: send a follow-up into the session
```

A session that stops making progress can be nudged with a follow-up message via `--id`;
a finished session's final output is the last `agent_event` with `event.type == "done"`
in its `--json` stream.

## Delegation prompt checklist

Include all of this — the delegate knows nothing about your thread:

- repository owner/name and **absolute local path**
- branch, PR, issue, or ticket identifiers
- current status and known blockers
- exact files or subsystems in scope; paths NOT to touch; dirty-worktree warnings
- whether to push, open a PR, or only report back
- checks/tests to run before declaring done
- the exact final report format (this is how you consume the result)

## Hygiene for long-lived local runtimes

- `cline update` periodically; `cline doctor` after upgrades.
- Schedules and connectors share the hub — `cline schedule list` and
  `cline connect --stop` are the control surfaces.
- Session state grows in `~/.cline/data/sessions/`; prune old sessions from
  `cline history` when disk matters.

---
Adapted from the OpenHands `agent-canvas-environment` skill (MIT), rewritten for the Cline CLI/hub runtime.
