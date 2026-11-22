## Configuration

Settings come from `.env`; command-line flags override them.

| `.env` variable | CLI flag | Required | Default | Meaning |
| --- | --- | --- | --- | --- |
| `ANTHROPIC_API_KEY` | `--api-key` | yes | – | Claude API key (`sk-ant-...`). Prefer `.env`: a flag value shows up in shell history and the process list |
| `CLAUDE_MODEL` | `--model` | no | `claude-opus-5-5` | Model ID |
| `MAX_TOKENS` | `--max-tokens` | no | `16000` | Max output tokens per response. Thinking counts toward this, so don't set it low (1024 truncates answers) |
| `CLAUDE_EFFORT` | `--effort` | no | model default | `low` / `medium` / `high` / `xhigh` / `max` |
| `USE_UV` | `--use-uv` / `--no-use-uv` | no | `0` | `1` launches MCP servers with `uv run`; `0` uses the current Python interpreter |
| – | `--server PATH` | no | – | Add another MCP server script (repeatable). Its tools are offered to Claude too |
| – | `-q`, `--query TEXT` | no | – | Ask one question, print the answer, exit |

> `.env` holds your secret key and is listed in `.gitignore`. Never commit it.
