## Usage

```bash
uv run mcp-claude-poc                     # interactive chat (starts the server for you)
uv run python -m mcp_claude_poc.main      # equivalent
uv run mcp-claude-poc --help
```

Examples:

```bash
uv run mcp-claude-poc -q "What does @report.pdf say?"
uv run mcp-claude-poc --model claude-sonnet-5-5
uv run mcp-claude-poc --max-tokens 32000 --effort high
uv run mcp-claude-poc --server path/to/other_server.py
```

Inside the chat:

| Input | What happens |
| --- | --- |
| `What is the condenser tower height?` | Claude answers, calling `read_doc` if needed |
| `Summarize @report.pdf` | `@doc_id` inlines that document into the question (press `@` for completion) |
| `/summarize plan.md` | Runs the server's `summarize` prompt (press `/` for completion) |
| `/format deposition.md` | Runs the `format` prompt; Claude rewrites the doc via `write_doc` |
| `Ctrl+C` / `Ctrl+D` | Quit |

Available documents: `deposition.md`, `report.pdf`, `financials.docx`, `outlook.pdf`, `plan.md`, `spec.txt`.
They live in memory, so `write_doc` edits are lost when the app exits.
