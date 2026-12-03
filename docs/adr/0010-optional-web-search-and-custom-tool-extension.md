# 0010. Optional Tavily web search and extension through plain LangChain tools

## Status

Accepted, retrospective, inferred 2026-12-03

## Context

Users want to add internal integrations (JIRA, CI/CD, internal docs) and optionally web search, without forking the CLI.

## Decision

- `create_agent(config, extra_tools=[...])` accepts any LangChain `@tool` functions and appends them to the DeepAgents tool set (`agent.py`, `examples/custom_tools.py`).
- Web search is opt-in (`DEEPAGENT_ENABLE_SEARCH` / `--search`) and requires the `search` extra (`tavily-python`) plus `TAVILY_API_KEY`. If the package is missing or the key is empty, the tool is skipped silently.

## Consequences

Positive:
- The extension API is just LangChain tools; the examples show the pattern with mock JIRA, pipeline and docs tools.

Negative:
- Custom tools are available only through the library API; the CLI has no plugin loading.
- `--search` without the package or key fails silently, so the user sees no search tool and no warning.
- Custom tools are not added to `interrupt_on`, so they run without approval.

## Alternatives considered

None recorded.

## Evidence

- `src/deepagent_azure_cli/agent.py` (`_build_extra_tools`, `create_agent`)
- `examples/custom_tools.py`, `examples/basic_usage.py`
- `pyproject.toml` (`[project.optional-dependencies] search`, `all`)
- `README.md` "Adding Custom Tools"
