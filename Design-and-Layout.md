## Design notes

- **Async client.** Uses `AsyncAnthropic` so API calls don't block the event loop that also runs the MCP sessions.
- **Thinking.** Not configured explicitly. Current models (Opus 5.5, Sonnet 5.5, Fable 5.x) run adaptive thinking by default and **reject** the old `{"type": "enabled", "budget_tokens": N}` form. Control depth with `CLAUDE_EFFORT` / `--effort`.
- **Refusal fallback.** For `claude-opus-5-5` (and the other models listed in `core/claude_client.py`), requests opt into the server-side refusal fallback (`fallbacks: "default"`, beta `server-side-fallback-2026-07-01`). If a safety classifier declines, the API retries on a fallback model within the same call. To turn it off, remove the model from `FALLBACK_MODELS`.
- **Conversation history.** The full assistant `content` (including thinking blocks) is sent back on every turn, as the API requires.

## Project layout

```text
mcp-claude-poc/
├── .env.example            # template for .env
├── pyproject.toml          # deps + console scripts
├── scripts/
│   └── build_wiki.py       # builds the GitHub Wiki from this README (--push publishes it)
├── uv.lock
└── src/mcp_claude_poc/
    ├── main.py             # entry point (console script: mcp-claude-poc)
    ├── config.py           # .env + command-line settings
    ├── agents/
    │   ├── base_agent.py     # Agent: tool-use loop (Claude <-> MCP tools)
    │   └── doc_agent.py      # DocAgent(Agent): @mentions and /prompt commands
    ├── client/mcp_client.py
    ├── constants/
    │   ├── __init__.py       # re-exports: from mcp_claude_poc.constants import ROLE_USER
    │   └── roles.py          # ROLE_USER, ROLE_ASSISTANT, Role type
    ├── core/
    │   ├── claude_client.py  # ClaudeClient: Claude API wrapper
    │   └── cli.py            # interactive prompt UI with completion
    └── server/mcp_server.py  # DocumentMCP server (console script: mcp-claude-poc-server)
```
