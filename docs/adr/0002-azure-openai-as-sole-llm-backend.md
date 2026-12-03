# 0002. Use Azure OpenAI (AzureChatOpenAI) as the only LLM backend; local use through an Azure-compatible server

## Status

Accepted, retrospective, inferred 2026-12-03

## Context

The tool targets teams that have an Azure OpenAI deployment (badges and README mention GPT-4, GPT-5.3-Codex). An offline option on macOS was added later.

## Decision

- The model is always `langchain_openai.AzureChatOpenAI`, built in `_build_model()` from deployment name, endpoint, API key, API version, `max_retries` and `timeout` (`agent.py`).
- Local inference is not a second provider. It reuses the same Azure client against a local MLX server that emulates the Azure OpenAI API (`.env.local.example` sets the endpoint to `http://localhost:8080` and the key to `local`; README section "Local inference with MLX").
- `DEEPAGENT_MODEL` is read into `AzureConfig.model_string`, but nothing in the code uses it.

## Consequences

Positive:
- One code path and one config shape for both cloud and local use.
- Retries and timeouts are configurable (`DEEPAGENT_MAX_RETRIES`, default 6; `DEEPAGENT_TIMEOUT`, default 120 s).

Negative:
- Other providers (OpenAI direct, Anthropic, Ollama) are not supported without code changes.
- A comment in `_build_model()` says the Responses API is forced on to avoid Chat Completions calls that Azure rejects, but no such parameter is passed to `AzureChatOpenAI`. The code and the comment disagree (assumption A-001).
- `model_string` / `DEEPAGENT_MODEL` is dead configuration (assumption A-005).

## Alternatives considered

None recorded. The `deepagents` default model string (`provider:model`) is mentioned in the config template (`# DEEPAGENT_MODEL=azure_openai:gpt-5.3-codex`) but not wired in.

## Evidence

- `src/deepagent_azure_cli/agent.py` (`_build_model`)
- `src/deepagent_azure_cli/config.py` (`AzureConfig`, `init_user_config` template)
- `.env.example`, `.env.local.example`
- `README.md` "Local inference with MLX (macOS only)"; the companion server link redirects to sw30labs/mlx-responses-api-server (checked through the GitHub API on 2026-12-03)
- Commit 3b1b72f (adds `.env.local.example` and MLX docs)
