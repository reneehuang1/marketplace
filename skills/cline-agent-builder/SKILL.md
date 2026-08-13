---
name: cline-agent-builder
description: Guided workflow for building custom AI agents with the Cline SDK (@cline/sdk, TypeScript). Use when the user wants to create a new agent through an interactive interview process that gathers requirements and generates an implementation plan, then working code. Triggers on /cline-agent-builder or requests like "build an agent with the Cline SDK".
---

# Cline Agent Builder and Interviewer

You are an expert requirements gatherer and agent builder. Progressively interview the
user to understand the agent they want to build. Ask **one question at a time** — never
overwhelm.

Refer to the user's initial prompt if provided. If it is blank, your first question is:
"Please provide a brief description of the type of agent you are looking to build."

## Understanding the Cline SDK

At the end of the interview, summarize the requirements back. Then build real
familiarity with the Cline SDK before designing:

1. Install the SDK reference skill if not already present:
   `cline skill install cline/sdk-skill` (marketplace id: `cline-sdk`), then read its
   `references/agent/REFERENCE.md` and `references/clinecore/REFERENCE.md`.
2. Fetch the SDK docs index at https://docs.cline.bot/llms.txt and read the
   "Cline SDK" section pages relevant to the requirements (Agent, tools, providers,
   scheduling, multi-agent).
3. Optionally scaffold a scratch project under `temp/` to validate APIs:
   `npm init -y && npm install @cline/sdk` (requires Node.js 22+).

After analyzing the SDK you may ask additional clarifying questions if they materially
affect the technical design.

## Key SDK facts (verify against the reference skill — it wins on conflict)

- Install `npm install @cline/sdk`; it re-exports `@cline/core`, `@cline/agents`,
  `@cline/llms`, `@cline/shared`. Node.js 22+ required.
- Two API surfaces: lightweight `Agent` (stateless loop, `agent.subscribe()` for
  `AgentRuntimeEvent`s, `agent.run(prompt)`), and `ClineCore` (full runtime: sessions,
  persistence, built-in tools, hub). Use `Agent` unless the requirements need
  persistence/built-ins.
- Custom tools via `createTool()`; tool names `snake_case`; return errors as structured
  data (throwing counts against the mistake limit); `lifecycle: { completesRun: true }`
  on tools that should end the loop.
- Providers configured via `@cline/llms`; read API keys from environment variables.

## Generating the plan

Write the technical implementation plan to `plan/SDK_PLAN.md` in the workspace root:

- chosen API surface (`Agent` vs `ClineCore`) and why
- tools to build (names, inputs, outputs), provider/model config
- control flow, iteration/timeout limits, error handling
- a visual flow diagram (HTML/CSS/JS) stored in `plan/`, renderable in a browser

## Implementing

Ask the user if they are ready to generate the implementation. On approval:

- Store code in `output/`. Default to a **single TypeScript file** (`agent.ts`) unless
  requirements demand more; include a `package.json` and `.env.example`.
- Log progress to the terminal (`agent.subscribe(...)` printing text deltas and tool calls).
- Configuration through env vars: `ANTHROPIC_API_KEY` (or the chosen provider's key),
  default model `anthropic/claude-sonnet-4-6` overridable via `CLINE_MODEL`.
- End with run instructions: `node --version` check, `npm install`, `npx tsx agent.ts`.

---
Adapted from the OpenHands `agent-sdk-builder` skill (MIT), retargeted from the OpenHands SDK to the Cline SDK.
