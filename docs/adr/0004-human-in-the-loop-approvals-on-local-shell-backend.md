# 0004. Human-in-the-loop approval for shell and writes on an unsandboxed local backend

## Status

Accepted, retrospective, inferred 2026-12-03

## Context

The agent runs shell commands and edits files on the user's machine. The README lists "Human-in-the-loop: approves shell commands and file writes before execution" as a core feature.

## Decision

- The backend is `LocalShellBackend(root_dir=<abs root>, virtual_mode=False)`, so tools act on the real filesystem and shell rooted at the working directory (`agent.py`).
- `_build_interrupt_config()` sets LangGraph `interrupt_on` for `execute` when `approve_shell` is on (default true), for `write_file` and `edit_file` when `approve_writes` is on (default true), and for `read_file` only when `DEEPAGENT_APPROVE_READS=true` (default false).
- `--no-approve` ("YOLO mode") turns off both shell and write approvals.
- The TUI detects pending interrupts from `agent.get_state(...).tasks[].interrupts`, reads the `action_requests` payload, shows an Approve/Reject dock, and resumes with `Command(resume={"decisions": [...]})`. It sends one decision per pending request, so approving or rejecting applies to the whole batch (`tui/hitl.py`, `tui/app.py`).
- Unknown interrupt payloads fall back to tool name `unknown`.

## Consequences

Positive:
- Destructive actions need an explicit human click by default.
- Approval details show the command (up to 800 chars) or a content preview of the write.

Negative:
- There is no sandbox (`virtual_mode=False`). With `--no-approve`, the model has unrestricted shell access as the user.
- Batch approval: when several actions are pending, one click approves or rejects all of them, but only the first is shown in the dock (`find_pending_approval` returns the first `action_request` and a count).
- Rejection ends the turn locally ("Action rejected.") and does not resume the graph with the reject decision. The `reject` branch of `build_decisions` is never sent from the TUI (assumption A-006).
- One-shot mode (`-m`) uses `agent.invoke` and does not handle interrupts. With approvals on, a one-shot run that needs approval stops at the interrupt without prompting (assumption A-007).

## Alternatives considered

None recorded. `virtual_mode=True` (DeepAgents' virtual filesystem) is visible as the rejected value of the flag, but no rationale is written down.

## Evidence

- `src/deepagent_azure_cli/agent.py` (`_build_interrupt_config`, `LocalShellBackend(..., virtual_mode=False)`)
- `src/deepagent_azure_cli/tui/hitl.py`, `src/deepagent_azure_cli/tui/app.py` (`_check_interrupts`, `_resume_after_approval`, `_resume_worker`)
- `src/deepagent_azure_cli/cli.py` (`--no-approve`, `_run_oneshot`)
- `README.md` "What You Get", "Improved HITL payloads" (v0.2.0)
- Commit 52f2af6
