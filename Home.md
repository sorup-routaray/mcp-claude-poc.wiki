# mcp-claude-poc wiki

A command-line chat app where **Claude** answers questions about a small set of documents served by an **MCP (Model Context Protocol) server**.

```text
┌──────────────────────┐
│         You          │
└──────────────────────┘
      │          ▲
      │ question │ answer
      ▼          │
┌──────────────────────┐
│ CLI (prompt_toolkit) │
└──────────────────────┘
      │          ▲
      │ query    │ answer
      ▼          │
┌──────────────────────┐   1. messages + tools    ┌──────────────┐  HTTPS  ┌────────────┐
│       DocAgent       │ ───────────────────────> │ ClaudeClient │ ──────> │ Claude API │
│   (tool-use loop)    │ <─────────────────────── │              │ <────── │            │
└──────────────────────┘   2. tool_use or text    └──────────────┘         └────────────┘
      │          ▲
      │ 3. call  │ 4. tool
      │    tool  │    result
      ▼          │
┌──────────────────────┐
│      MCPClient       │
└──────────────────────┘
      │          ▲
      │  stdio   │
      │ JSON-RPC │
      ▼          │
┌──────────────────────┐
│  DocumentMCP server  │
│    (subprocess)      │
└──────────────────────┘
```

DocAgent sits in the middle. Claude never talks to the MCP server directly: it only *asks* for a tool call (`tool_use`), DocAgent runs it through `MCPClient`, and sends the result back to Claude. This repeats until Claude replies with text.

One question, step by step:

```mermaid
sequenceDiagram
    actor You
    participant CLI as CLI (prompt_toolkit)
    participant Agent as DocAgent
    participant Claude as ClaudeClient → Claude API
    participant MCP as MCPClient → DocumentMCP server

    You->>CLI: "Summarize @report.pdf"
    CLI->>Agent: run(query)
    Agent->>MCP: read @mentioned docs + list tools
    MCP-->>Agent: document content, tools (read_doc, write_doc)
    Agent->>Claude: 1. messages + tools
    loop while Claude asks for a tool (max 20 rounds)
        Claude-->>Agent: 2. tool_use (e.g. read_doc)
        Agent->>MCP: 3. call_tool("read_doc", {doc_id})
        MCP-->>Agent: 4. tool result
        Agent->>Claude: tool_result + full history
    end
    Claude-->>Agent: 2. text answer (stop_reason end_turn)
    Agent-->>CLI: answer
    CLI-->>You: prints the response
```

| Part | File | What it does |
| --- | --- | --- |
| **Server** | `server/mcp_server.py` | MCP server `DocumentMCP`. Tools: `read_doc`, `write_doc`. Resources: `docs://documents`, `docs://documents/{doc_id}`. Prompts: `format`, `summarize` |
| **Client** | `client/mcp_client.py` | Async wrapper around the MCP `ClientSession`; launches a server as a subprocess over stdio |
| **Agent** | `agents/base_agent.py` + `agents/doc_agent.py` | `Agent` runs the tool-use loop; `DocAgent` adds document features on top (see [Agent](Agent)) |
| **Claude client** | `core/claude_client.py` | `ClaudeClient`: async wrapper around the Claude API |
| **Main app** | `main.py` | Starts the server(s), gives Claude their tools, and runs an interactive prompt (or a single `--query`). Claude calls tools in a loop until it has an answer |

## Pages

| Page | What it covers |
| --- | --- |
| [Getting Started](Getting-Started) | Quickstart and requirements |
| [Agent](Agent) | DocAgent, Agent loop and ClaudeClient |
| [How Claude Chooses a Tool](How-Claude-Chooses-a-Tool) | Tool menu, tool_use, routing, tool_result |
| [Configuration](Configuration) | .env variables and command-line flags |
| [Usage](Usage) | Running the chat, @mentions, /commands |
| [At Mention Completion](At-Mention-Completion) | How @ completion finds document names |
| [Running Components](Running-Components) | Chat app, server, client smoke test, Inspector |
| [Testing](Testing) | Smoke test and MCP Inspector |
| [Troubleshooting](Troubleshooting) | Common errors and fixes |
| [Design and Layout](Design-and-Layout) | Design notes and project layout |

> Generated from the project's `README.md` by `scripts/build_wiki.py`. Edit the README, then rerun the script; edits made here are overwritten.
