# 0006. In-memory checkpointing by default, optional SQLite

## Status

Accepted, retrospective, inferred 2026-12-03

## Context

LangGraph needs a checkpointer for multi-turn threads and for human-in-the-loop interrupts and resumes.

## Decision

`_build_checkpointer()` returns `langgraph.checkpoint.sqlite.SqliteSaver.from_conn_string(path)` when `DEEPAGENT_CHECKPOINT_DB` / `--checkpoint-db` is set (creating parent directories), and otherwise falls back to `MemorySaver`. An `ImportError` for the SQLite saver also falls back to memory, silently. `langgraph-checkpoint-sqlite>=2.0.0` is a hard dependency.

## Consequences

Positive:
- Zero-config start, and HITL works in memory.

Negative:
- The README advertises "Session persistence: resume conversations across restarts", but the TUI creates a fresh `uuid4` thread id on every launch and on `/new`, and there is no flag to pass an existing thread id. Persistence across restarts is therefore not reachable from the CLI (assumption A-010).
- In `langgraph-checkpoint-sqlite` 2.x, `SqliteSaver.from_conn_string` is documented as a context manager. Using its return value directly as a checkpointer may fail at runtime (inferred, unverified; assumption A-011).
- A failure to import the SQLite saver silently degrades to memory with no warning.

## Alternatives considered

None recorded.

## Evidence

- `src/deepagent_azure_cli/agent.py` (`_build_checkpointer`)
- `src/deepagent_azure_cli/tui/app.py` (`thread_id = str(uuid.uuid4())`, `/new`)
- `src/deepagent_azure_cli/cli.py` (`_run_oneshot` uses a new uuid)
- `README.md` "What You Get"
- `pyproject.toml`
