## Run each component

Run all commands from the project root. Each component can be started in several equivalent ways.

> `uv run main.py` does **not** work: there is no `main.py` in the project root (it's in `src/mcp_claude_poc/`). Use one of the forms below.

| Component | What it starts | Needs API key |
| --- | --- | --- |
| [Chat app](#1-chat-app-client--claude--server) | Chat UI + Claude + DocumentMCP server (auto-started) | yes |
| [MCP server](#2-mcp-server-only) | DocumentMCP server on stdio | no |
| [MCP client smoke test](#3-mcp-client-smoke-test) | Server + client; lists tools, prompts, docs | no |
| [MCP Inspector](#4-mcp-inspector) | Server + browser UI for manual calls | no |

### 1. Chat app (client + Claude + server)

`main.py` starts the server for you, so you don't run the server separately.

```powershell
# a) console script (recommended)
uv run mcp-claude-poc

# b) as a module
uv run python -m mcp_claude_poc.main

# c) by file path
uv run python src/mcp_claude_poc/main.py

# d) inside an activated venv (after `uv sync` or `pip install -e .`)
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
mcp-claude-poc
```

Passing the API key (pick one):

```powershell
# .env file (recommended)
Copy-Item .env.example .env     # then set ANTHROPIC_API_KEY=sk-ant-...

# environment variable, current PowerShell session
$env:ANTHROPIC_API_KEY = "sk-ant-..."
uv run mcp-claude-poc

# command-line flag (visible in shell history and process list)
uv run mcp-claude-poc --api-key sk-ant-...
```

```bash
# environment variable, one command (bash / Git Bash)
ANTHROPIC_API_KEY=sk-ant-... uv run mcp-claude-poc
```

With other options (see [Configuration](Configuration) for all flags):

```powershell
uv run mcp-claude-poc -q "Summarize @report.pdf"            # one question, then exit
uv run mcp-claude-poc --model claude-sonnet-5-5 --effort high
uv run mcp-claude-poc --server path\to\other_server.py      # add another MCP server
uv run python -m mcp_claude_poc.main -- --effort high       # `--` separates app flags from uv's
```

### 2. MCP server only

Speaks MCP over stdio and waits for JSON-RPC on stdin. Use this to plug it into another MCP host (details in [Run the server alone](#run-the-server-alone)).

```powershell
uv run mcp-claude-poc-server                         # console script
uv run python -m mcp_claude_poc.server.mcp_server    # as a module
uv run python src/mcp_claude_poc/server/mcp_server.py
```

### 3. MCP client smoke test

Starts the server through `MCPClient` and prints what it exposes. No Claude call.

```powershell
uv run python -m mcp_claude_poc.client.mcp_client
uv run python src/mcp_claude_poc/client/mcp_client.py
```

### 4. MCP Inspector

Browser UI to call the server's tools, resources and prompts by hand (Node.js 22+). Details in [Testing](Testing#mcp-inspector-browser-ui).

```powershell
npx @modelcontextprotocol/inspector uv run --project . python src/mcp_claude_poc/server/mcp_server.py
uv run mcp dev src/mcp_claude_poc/server/mcp_server.py
```

## Run the server alone

The server speaks MCP over **stdio**, so running it by hand just waits for JSON-RPC on stdin. Use it to wire the server into another MCP host or the Inspector.

```bash
uv run mcp-claude-poc-server
# equivalent:
uv run python src/mcp_claude_poc/server/mcp_server.py
```

Stop it with `Ctrl+C`.

**Claude Desktop** (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "documents": {
      "command": "uv",
      "args": ["run", "--project", "C:/path/to/mcp-claude-poc", "mcp-claude-poc-server"]
    }
  }
}
```

**Claude Code:**

```bash
claude mcp add documents -- uv run --project C:/path/to/mcp-claude-poc mcp-claude-poc-server
```
