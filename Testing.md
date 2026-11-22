## Testing

### Client smoke test (no Claude or API key needed)

Starts the server, then lists its tools, prompts and documents:

```bash
uv run python -m mcp_claude_poc.client.mcp_client
```

Expected output:

```text
Tools:   ['read_doc', 'write_doc']
Prompts: ['format', 'summarize']
Docs:    ['deposition.md', 'report.pdf', 'financials.docx', 'outlook.pdf', 'plan.md', 'spec.txt']
```

### MCP Inspector (browser UI)

The [MCP Inspector](https://github.com/modelcontextprotocol/inspector) lets you call tools, read resources and render prompts by hand. Requires Node.js 22+.

**Start it** (pick one):

```bash
# Option A: through the MCP CLI bundled with mcp[cli]
uv run mcp dev src/mcp_claude_poc/server/mcp_server.py

# Option B: run the server in this project's .venv (recommended on Windows)
npx @modelcontextprotocol/inspector uv run --project . python src/mcp_claude_poc/server/mcp_server.py
```

The first run asks to install the `@modelcontextprotocol/inspector` npm package. Answer `y`.

**Use it:** the terminal prints a URL like `http://localhost:6274/?MCP_PROXY_AUTH_TOKEN=...` (UI on port 6274, proxy on 6277).

1. Open the **full URL, including the token** (it usually opens automatically).
2. Check **Transport Type = STDIO**. Command and arguments are pre-filled. Click **Connect**.
3. Try the tabs:
   - **Tools** → *List Tools* → `read_doc` → `doc_id = report.pdf` → *Run Tool*
   - **Resources** → *List Resources* → `docs://documents`; *List Templates* → `docs://documents/{doc_id}`
   - **Prompts** → *List Prompts* → `summarize` → `doc_id = plan.md` → *Get Prompt*
4. Stop with `Ctrl+C`.
