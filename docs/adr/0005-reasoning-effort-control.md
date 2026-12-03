# 0005. Expose LLM reasoning effort as a first-class setting

## Status

Accepted, retrospective, inferred 2026-12-03

## Context

Reasoning-capable Azure deployments (GPT-5 / Codex class) accept a `reasoning_effort` parameter. Release 0.2.0 added control over it.

## Decision

- `DEEPAGENT_REASONING_EFFORT` (default `medium`), `--effort low|medium|high`, and the shortcut flags `--effort-low/--effort-medium/--effort-high`. Shortcut flags win over `--effort` (`cli.py`, comment "Priority order is intentional").
- `_normalize_reasoning_effort()` accepts `low|medium|high`, maps the local alias `xhigh` to `high`, and returns `None` (parameter omitted) for any other value. The value is passed as the explicit `reasoning_effort` field of `AzureChatOpenAI`, not through `model_kwargs`, to avoid a LangChain warning (`agent.py`).
- `/init` uses a separate agent built with `reasoning_effort_override="high"` (ADR 0009).

## Consequences

Positive:
- Cost and latency can be tuned per run without editing config.

Negative:
- A code comment says "Keep this explicit so odd env values fail fast", but an invalid env value is silently dropped (returns `None`) rather than raising (assumption A-008).
- `_get_init_agent()` builds `AppConfig(azure=self.config.azure, agent=self.config.agent)`, which shares the same `AgentConfig` object, then sets `init_config.agent.reasoning_effort = "high"`. After the first `/init`, the session's displayed config (`/config`) reports `high` even though the main agent was built with the original effort (assumption A-009).

## Alternatives considered

None recorded.

## Evidence

- `src/deepagent_azure_cli/agent.py` (`_normalize_reasoning_effort`, `_build_model`)
- `src/deepagent_azure_cli/cli.py` (effort options)
- `src/deepagent_azure_cli/tui/app.py` (`_get_init_agent`)
- `README.md` "What's New in v0.2.0"
- Commit 52f2af6
