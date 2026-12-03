# 0007. Replace the Rich REPL with a Textual TUI, keeping a compatibility shim and never rendering raw JSON

## Status

Accepted, retrospective, inferred 2026-12-03

## Context

The alpha (cc24294) shipped a 335-line Rich REPL in `repl.py`. Release 0.2 (52f2af6) rewrote the interactive experience: "replaced the Rich-only REPL with a full Textual terminal UI featuring a scrollable timeline, streaming output, and inline Approve/Reject buttons".

## Decision

- `tui/app.py` (`DeepAgentTUI`) contains a header, a `Timeline` (`VerticalScroll` of one-line `Static` events), an `ApprovalDock`, a `TextArea` prompt (submitted with Ctrl+S) and a footer. Bindings are Ctrl+C (quit) and Ctrl+L (copy the last assistant response); commit 3b1b72f removed unused clipboard bindings.
- The agent is streamed with `stream_mode="updates"` in an exclusive Textual worker. Stdout is redirected to a buffer to suppress dependency output. LangGraph `Overwrite` wrappers are unwrapped (fixed in 3b1b72f).
- UI event dataclasses (`tui/events.py`) decouple LangGraph messages from what is rendered. `tui/renderer.py` has a hard rule, "never emit raw JSON dumps or Python-literal blocks": dict values are shown as `<dict N keys>`, JSON-looking tool results as a char count, and multi-line results as a line count plus 12 lines.
- `repl.py` keeps the `AgentREPL` class as a thin shim that runs `DeepAgentTUI`, so `cli.py` is unchanged.
- Session commands: `/new`, `/init`, `/config`, `/help`, `/quit` (`/exit`, `/q`).

## Consequences

Positive:
- A readable timeline and inline approvals; tool noise is summarised.

Negative:
- Prompt submission is Ctrl+S (in `on_key`), which the README's shortcut table does not document. The `on_text_area_submitted` handler is a no-op.
- The comment in `_stream_worker` says updates are posted "via call_from_thread", but the code calls `_emit` directly. The worker is an async coroutine on the UI loop, and the synchronous `agent.stream` loop runs on that loop and may block the UI during long steps (inferred; assumption A-012).
- Token-usage de-duplication keys on `id(msg)`, which can be reused for different objects.

## Alternatives considered

The Rich-only REPL (the alpha implementation) was replaced. The reasons are given only as features in the README.

## Evidence

- `src/deepagent_azure_cli/tui/app.py`, `tui/widgets.py`, `tui/events.py`, `tui/renderer.py`
- `src/deepagent_azure_cli/repl.py`
- `README.md` "What's New in v0.2.0", "TUI Commands", "Keyboard Shortcuts"
- Commits cc24294, 52f2af6, 3b1b72f
