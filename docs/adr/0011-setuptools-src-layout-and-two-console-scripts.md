# 0011. Pure-Python setuptools package with a src layout and two console scripts

## Status

Accepted, retrospective, inferred 2026-12-03

## Context

The README promises "Zero binaries: pure Python, installs from PyPI or clones from git".

## Decision

- setuptools build backend, `src/` layout (`[tool.setuptools.packages.find] where = ["src"]`), Python `>=3.11,<4.0`, MIT licence.
- Two entry points for the same function: `deepagent-azure` and the short alias `daz` (`deepagent_azure_cli.cli:main`).
- Dependencies are lower bounds only (no lock file). The version (`0.2.0`) is declared in both `pyproject.toml` and `__init__.py`.
- Heavy imports (the agent factory and TUI) are deferred inside `main()` "to keep startup fast".

## Consequences

Positive:
- `pip install -e .` or `pip install git+...` works anywhere Python 3.11+ runs.

Negative:
- Lower-bound-only dependencies on fast-moving packages (`deepagents`, `langchain-openai`, `textual`) make installs non-reproducible.
- There are no tests and no CI in the repository.
- The README install URLs and `[project.urls]` point to `github.com/ai-agents-cybersecurity/deepagent-azure-cli`, which GitHub now redirects to `sw30labs/deepagent-azure-cli`. No PyPI release was verified (assumption A-015).

## Alternatives considered

None recorded.

## Evidence

- `pyproject.toml`
- `src/deepagent_azure_cli/__init__.py`
- `src/deepagent_azure_cli/cli.py` (deferred import comment)
- `LICENSE` (MIT, 2026 Nicolas Cravino)
- `README.md` "Quick Start", "Project Structure"
- GitHub API, 2026-12-03: `repos/ai-agents-cybersecurity/deepagent-azure-cli` resolves to `sw30labs/deepagent-azure-cli`
