# Architecture Decision Records

Retrospective ADRs for `deepagent-azure-cli`, reconstructed on 2026-12-03 from a full read of the default branch at `3b1b72f`. Each ADR is marked "Accepted, retrospective, inferred". Rationales are taken from code, comments, README and commit messages. Where the reason is inferred, the inference is logged in [`../assumptions.md`](../assumptions.md).

| # | Title | Status |
|---|---|---|
| [0001](0001-thin-wrapper-over-langchain-deepagents.md) | Build the CLI as a thin wrapper over LangChain DeepAgents | Accepted (retrospective) |
| [0002](0002-azure-openai-as-sole-llm-backend.md) | Azure OpenAI as the only LLM backend; local use through an Azure-compatible server | Accepted (retrospective) |
| [0003](0003-layered-env-configuration.md) | Layered, environment-variable-first configuration with forgiving parsing | Accepted (retrospective) |
| [0004](0004-human-in-the-loop-approvals-on-local-shell-backend.md) | Human-in-the-loop approval for shell and writes on an unsandboxed local backend | Accepted (retrospective) |
| [0005](0005-reasoning-effort-control.md) | Expose LLM reasoning effort as a first-class setting | Accepted (retrospective) |
| [0006](0006-in-memory-default-with-optional-sqlite-checkpointing.md) | In-memory checkpointing by default, optional SQLite | Accepted (retrospective) |
| [0007](0007-textual-tui-replacing-rich-repl.md) | Textual TUI replacing the Rich REPL; never render raw JSON | Accepted (retrospective) |
| [0008](0008-daily-jsonl-interaction-logging.md) | Append-only daily JSONL interaction log with token usage | Accepted (retrospective) |
| [0009](0009-init-command-builds-agents-md-with-reflection.md) | `/init` builds `agents.md` with a high-effort agent and a reflection sub-agent | Accepted (retrospective) |
| [0010](0010-optional-web-search-and-custom-tool-extension.md) | Optional Tavily web search and extension through LangChain tools | Accepted (retrospective) |
| [0011](0011-setuptools-src-layout-and-two-console-scripts.md) | Pure-Python setuptools package, src layout, two console scripts | Accepted (retrospective) |

## Format

Each ADR has these sections: Title, Status, Context, Decision, Consequences (positive and negative), Alternatives considered, Evidence (file paths and commit SHAs). New decisions should take the next free number.
