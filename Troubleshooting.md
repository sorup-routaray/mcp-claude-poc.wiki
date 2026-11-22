## Troubleshooting

| Problem | Fix |
| --- | --- |
| `ANTHROPIC_API_KEY is missing` | Put the key in `.env` (the value must not be empty) |
| `Error: ... authentication_error` | The key is invalid |
| `[Response truncated: raise MAX_TOKENS ...]` | Increase `MAX_TOKENS` or `--max-tokens` |
| `[Claude declined this request ...]` | A safety classifier refused, and the fallback model refused too |
| `Script not found` | Wrong `--server` path |
| `uv: command not found` while chatting | Set `USE_UV=0` or install uv |
| `npx not found` | Install Node.js 22+, then open a new terminal |
| Inspector ports 6274/6277 busy | Set `CLIENT_PORT` and `SERVER_PORT` before starting (PowerShell: `$env:CLIENT_PORT=8080`; cmd: `set CLIENT_PORT=8080`) |
| Inspector "Connection error / unauthorized" | Open the full URL with `MCP_PROXY_AUTH_TOKEN`, or paste the token under *Configuration → Proxy Session Token* |
| Inspector Option A fails to start the server | Use Option B, which runs the server in this project's `.venv` |
