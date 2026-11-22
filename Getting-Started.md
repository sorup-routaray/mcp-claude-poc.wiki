## Quickstart

```bash
cd mcp-claude-poc
uv sync                              # creates .venv, installs everything from uv.lock
cp .env.example .env                 # PowerShell: Copy-Item .env.example .env
# edit .env and set ANTHROPIC_API_KEY=sk-ant-...
uv run mcp-claude-poc                # starts the server for you and opens the chat
```

Try: `Summarize @report.pdf` or `/format deposition.md`.

## Requirements

| Component | Version | Notes |
| --- | --- | --- |
| Python | 3.14 (`requires-python >=3.14`) | Pinned in `.python-version`; `uv` installs it if missing |
| [uv](https://docs.astral.sh/uv/) | any recent | Package and environment manager |
| `anthropic` (Claude Python SDK) | 2.12.x (`>=2.12,<3`) | Built on `httpx2`; uses the async client |
| `mcp[cli]` (MCP Python SDK) | 2.3.x (`>=2.3,<3`) | Uses `MCPServer` (the 2.x replacement for `FastMCP`) |
| Default model | `claude-opus-5-5` | Thinking is always on; effort defaults to `medium` |
| Node.js | 22+ | Only for the MCP Inspector (`node -v`, `npx -v`) |
| Anthropic API key | – | From <https://platform.claude.com> (Settings → API keys) |

Install uv:

```powershell
# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Without uv (plain pip)

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate     macOS/Linux: source .venv/bin/activate
pip install -e .
```

Keep `USE_UV=0` in `.env` and drop the `uv run` prefix from the commands below.
