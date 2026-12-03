# 0009. `/init` builds or updates `agents.md` with a high-effort agent and a reflection sub-agent

## Status

Accepted, retrospective, inferred 2026-12-03

## Context

Coding agents work better with a project knowledge file. Release 0.2 added `/init`, which "bootstraps (or updates) an `agents.md` project knowledge file at the repository root, using high-effort reasoning and an automatic reflection sub-agent review pass" (README).

## Decision

- `/init` runs a separate, lazily created and cached agent built with `reasoning_effort_override="high"` (`_get_init_agent`).
- The workflow is entirely prompt-driven (`_build_init_prompt`): read and amend an existing `agents.md` or create it; build understanding from actual artifacts; cover architecture, entry points, runtime flow, configuration, tools, commands and dependencies; then "you MUST spin up a reflection sub-agent" (the DeepAgents `task` tool) and apply its findings.
- The prompt asks for "xhigh reasoning depth"; the API receives `high`, since `xhigh` maps to `high`.

## Consequences

Positive:
- Reuses DeepAgents sub-agents; no extra code for the review step.

Negative:
- Nothing enforces that the reflection sub-agent runs; it depends on model compliance.
- The file name is lowercase `agents.md`, while the common convention (and other sw30labs repos) uses `AGENTS.md`. On case-sensitive filesystems this can create a second file (inferred; assumption A-014).
- Shares the config-mutation side effect described in ADR 0005.

## Alternatives considered

None recorded.

## Evidence

- `src/deepagent_azure_cli/tui/app.py` (`_handle_command` `/init`, `_get_init_agent`, `_build_init_prompt`)
- `README.md` "TUI Commands", "What's New in v0.2.0"
- Commit 52f2af6
