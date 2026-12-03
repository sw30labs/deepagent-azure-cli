# 0008. Append-only daily JSONL interaction log with token usage

## Status

Accepted, retrospective, inferred 2026-12-03

## Context

Release 0.2 added cost attribution and debugging support: "every request/completion is logged to daily JSONL files ... with token-usage tracking" (README).

## Decision

- `DailyInteractionLogger` (`interaction_logger.py`) buffers records in memory and appends them to `~/.deepagent-azure/logs/deepagent-YYYY-MM-DD.jsonl`, grouped by each record's local-time day. Flushes happen on demand, at most every 10 s unless forced, and are forced at the end of a turn.
- Records: `request` (thread_id, turn_id, full user message) and `completion` (status `completed|interrupted|error|rejected`, token totals, error string).
- Token usage is extracted from LangChain `usage_metadata` or `response_metadata.token_usage` and summed per turn.
- Both the TUI and one-shot mode log.

## Consequences

Positive:
- Simple and grep-friendly, with no external service; rotation is one file per day.

Negative:
- Full prompt text is stored in plaintext under the home directory with no redaction or retention policy. Prompts may contain secrets pasted by users (assumption A-013).
- There is no opt-out flag. `_periodic_flush` is defined but never scheduled, so non-forced flushes happen only at turn boundaries.

## Alternatives considered

None recorded (for example LangSmith tracing or OpenTelemetry).

## Evidence

- `src/deepagent_azure_cli/interaction_logger.py`
- `src/deepagent_azure_cli/tui/app.py` (`_start_new_turn`, `_finish_turn`, `_periodic_flush`)
- `src/deepagent_azure_cli/cli.py` (`_run_oneshot`)
- Commit 52f2af6
