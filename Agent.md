## Agent

The app's agent is **DocAgent**, a **tool-using agent** for documents: Claude decides which MCP tools to call, the agent runs them, feeds the results back, and repeats until Claude has a final answer. It's built from these pieces:

| Piece | Role | Class / file |
| --- | --- | --- |
| Agent loop | Sends requests, runs tool calls, returns results, stops when done. Works with any MCP server | `Agent` – `agents/base_agent.py` |
| Document agent | Adds `@doc` mentions, `/prompt` commands and the document server on top of the loop | `DocAgent(Agent)` – `agents/doc_agent.py` |
| Model | Reasons and chooses tools | `ClaudeClient` – `core/claude_client.py` |
| Tools | Actions and data the agent can use | `MCPClient` sessions – `client/mcp_client.py` → `DocumentMCP` server |

```python
from mcp_claude_poc.agents.doc_agent import DocAgent
from mcp_claude_poc.core.claude_client import ClaudeClient

claude_client = ClaudeClient("claude-opus-5-5", max_tokens=16000, effort="medium")
agent = DocAgent(doc_client=doc_client, clients={"doc_client": doc_client}, claude_client=claude_client)
print(await agent.run("Summarize @report.pdf"))
```

To build another agent, subclass `Agent` and override `_process_query()` (for example `SqlAgent(Agent)`); the loop stays the same.

### `ClaudeClient`

A thin async wrapper around the Anthropic SDK. It makes **one** Messages API call per `send_message()`; it doesn't loop or run tools itself (that's `Agent`'s job).

```python
response = await claude_client.send_message(messages, system="...", tools=tools)
messages.append({"role": "assistant", "content": response.content})   # keep thinking/tool_use blocks
print(claude_client.text_from_message(response))
```

| Member | What it does |
| --- | --- |
| `__init__(model, max_tokens=16000, effort=None)` | Creates an `AsyncAnthropic` client (key from `ANTHROPIC_API_KEY`) |
| `send_message(messages, system=None, stop_sequences=None, tools=None)` | Calls `client.beta.messages.stream` and returns the final message (streaming, so large `max_tokens` values work). Sends optional params only when set; adds `output_config.effort` if `effort` is set; adds the refusal fallback for models in `FALLBACK_MODELS` |
| `text_from_message(message)` | Joins the `text` blocks of a response |

### Agent loop (`Agent.run`)

```text
user query ──> _process_query()            # DocAgent: @mentions inlined, /prompt commands expanded
          ──> _collect_tools()             # tools from every MCP server, name -> server routing
          ┌─> ClaudeClient.send_message(messages, tools)
          │        stop_reason == "tool_use"?
          │          yes: _run_tools() -> MCPClient.call_tool() -> tool_result blocks ─┐
          └──────────────────────────────────────────────────────────────────────────┘
                   no:  return text  ("refusal" / "max_tokens" are reported)
```

- **Max rounds:** `MAX_TOOL_ROUNDS = 20` tool round trips per question, so a runaway loop can't run (and bill) forever.
- **Multiple servers:** tools from every `--server` are offered to Claude. On a name clash, the first server wins.
- **Tool errors** (unknown tool, `MCPError`) go back to Claude as `tool_result` with `is_error: true`, so it can recover instead of crashing. A dead MCP server fails the turn with a `ConnectionError` instead.
- **Memory:** the conversation (`Agent.messages`) lives for the whole chat session, in memory only.
