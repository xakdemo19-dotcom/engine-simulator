# Project Agent Instructions (`agy-fast`)

This repository includes the **`agy-fast`** plugin at `.agents/plugins/agy-fast/` (MCP server + `SessionStart` hook + routing rules).

## Always Use `agy-fast`

All agent sessions working in this repository MUST prefer the `agy-fast` MCP tools whenever they are available, to reduce LLM turns, token usage, and latency:

- **`batch_search`** — run multiple code searches in a single call instead of sequential grep/search calls.
- **`quick_outline`** — inspect file symbols and structure before reading large files in full.
- **`read_slices`** — read targeted line ranges across one or more files in a single call.
- **`apply_edits`** — apply related, atomic multi-hunk or multi-file edits in a single call.
- **`run_checks`** — run lint, typecheck, build, or test commands concurrently with compact output.

Follow the detailed routing rules in [`.agents/plugins/agy-fast/rules/AGENTS.md`](.agents/plugins/agy-fast/rules/AGENTS.md).

## If `agy-fast` MCP Tools Are Not Loaded

If the `fast` MCP server tools (`batch_search`, `quick_outline`, `read_slices`, `apply_edits`, `run_checks`) are not active in your current session:

1. Verify the plugin exists at `.agents/plugins/agy-fast/`.
2. If your host only loads global plugins, install it from the repo copy or upstream:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/INK-Q/agy-fast/main/install.sh | sh
   ```
3. Inform the user to start a new session if required for MCP tools to activate.
