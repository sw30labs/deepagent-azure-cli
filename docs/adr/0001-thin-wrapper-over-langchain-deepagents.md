# 0001. Build the CLI as a thin wrapper over LangChain DeepAgents

## Status

Accepted, retrospective, inferred 2026-12-03

## Context

The project's stated goal is "a turnkey coding assistant CLI" comparable to Claude Code or Codex CLI, but wired to Azure OpenAI and extensible with custom tools (`README.md`). It needs file read/write/edit, shell execution, glob/grep, planning (todos) and sub-agents.

## Decision

Do not implement an agent loop. `create_agent()` in `src/deepagent_azure_cli/agent.py` calls `deepagents.create_deep_agent(...)` with a model, optional extra tools, a system prompt, a `LocalShellBackend`, an `interrupt_on` map and a LangGraph checkpointer, and returns the compiled LangGraph graph. All built-in capabilities (`write_todos`, `read_file`, `write_file`, `edit_file`, `ls`, `glob`, `grep`, `execute`, `task`) come from DeepAgents. The README describes the project as "a thin, opinionated wrapper".

## Consequences

Positive:
- Very small code base (about 1,400 lines in `src/`), with planning, file tools and sub-agents available without local implementation.
- The returned object is a standard LangGraph graph, so it can be used as a library (`invoke`/`stream` with a `thread_id`), as shown in `examples/basic_usage.py`.

Negative:
- Behaviour and tool names depend on the upstream `deepagents` API (`create_deep_agent`, `LocalShellBackend`, the `action_requests` interrupt payload). Dependencies are lower-bound only (`deepagents>=0.0.20`), so an upstream change can break the CLI without any change here.
- `deepagents-cli>=0.0.20` is declared in `pyproject.toml`, but nothing in the code imports it (see assumptions A-004).

## Alternatives considered

None recorded in the repository. A hand-written ReAct loop or another agent framework would be the obvious alternatives, but there is no evidence they were evaluated.

## Evidence

- `src/deepagent_azure_cli/agent.py` (`create_agent`, imports of `deepagents.create_deep_agent` and `deepagents.backends.LocalShellBackend`)
- `README.md` sections "Behind the Scenes" and "Using as a Library"
- `pyproject.toml` dependencies
- Commits cc24294 (initial alpha), 52f2af6 (release 0.2)
