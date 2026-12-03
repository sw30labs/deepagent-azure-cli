# 0003. Layered, environment-variable-first configuration with forgiving parsing

## Status

Accepted, retrospective, inferred 2026-12-03

## Context

Users configure the CLI with secrets (Azure API key) and per-project settings. Endpoint URLs copied from the Azure portal often contain full paths and an `api-version` query string, and environment variable names are often mistyped.

## Decision

- Configuration is read only from environment variables, loaded in this order (`config.py`): process environment, then `./.env` (loaded with `override=True`), then `~/.deepagent-azure/config.env` (loaded with `override=False`, so it only fills gaps), then built-in dataclass defaults. CLI flags are applied on top in `cli.py`.
- `AZURE_OPENAI_ENDPOINT` is reduced to `scheme://host`, and an `api-version` query parameter becomes the fallback API version.
- The deployment name is accepted under `AZURE_OPENAI_DEPLOYMENT_NAME`, `AZURE_OPENAI_DEPLOYMENT` or the typo `AZURE_OPENAT_DEPLOYMENT`.
- `deepagent-azure --init` writes a commented template to `~/.deepagent-azure/config.env`.
- `.env`, `*.env.local` and `config.env` are git-ignored.

## Consequences

Positive:
- Works with both base and full endpoint URLs and common env-name mistakes.
- Secrets stay outside the repository by default.

Negative:
- Because `./.env` is loaded with `override=True`, a local `.env` overrides variables already exported in the shell. This contradicts the module docstring, which says environment variables have the highest priority (assumption A-002).
- The API-version precedence in the code is `OPENAI_API_VERSION`, then `AZURE_OPENAI_API_VERSION`, then the URL query value, then `2025-04-01-preview`. The inline comment says the URL value is tried first. The `AzureConfig` dataclass default (`2024-08-01-preview`) and `examples/basic_usage.py` (`2024-08-01-preview`) also differ from the loader default (assumption A-003).
- The `--endpoint` CLI override is not run through `_extract_base_endpoint`, so a full URL passed by flag is not normalised.

## Alternatives considered

None recorded. A TOML/YAML config file or a keyring for the API key would be alternatives; neither is present.

## Evidence

- `src/deepagent_azure_cli/config.py` (`_load_env_files`, `_extract_base_endpoint`, `_extract_api_version_from_endpoint`, `load_config`, `init_user_config`)
- `src/deepagent_azure_cli/cli.py` (CLI overrides)
- `.gitignore` ("Secrets — NEVER commit these")
- `README.md` "Configuration" table and "Smart endpoint parsing"
