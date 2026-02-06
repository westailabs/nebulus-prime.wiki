# MCP Server

The MCP (Model Context Protocol) Server provides extended tool capabilities for AI agents. It's a custom FastMCP/FastAPI server that gives AI models access to file operations, web search, terminal commands, and more.

## Access

- **URL**: http://localhost:8002
- **API Docs**: http://localhost:8002/docs
- **Dashboard**: http://localhost:8002/static/

## Tool Categories

### File Operations

| Tool | Description |
|------|-------------|
| **read_file** | Read file contents from the workspace |
| **write_file** | Write content to a file |
| **edit_file** | Make targeted edits to existing files |
| **list_directory** | List files and directories |
| **search_code** | Search for patterns in code files |

All file operations are restricted to the `/workspace` directory (project root mounted via Docker volume).

### Web Access

| Tool | Description |
|------|-------------|
| **web_search** | Search the web via DuckDuckGo |
| **scrape_url** | Extract content from a URL |

### Terminal Access

| Tool | Description |
|------|-------------|
| **run_command** | Execute whitelisted shell commands |

**Safety**: Only pre-approved commands are allowed:
- `git` operations
- `pytest` test execution
- `grep`, `find` for searching
- `ls`, `cat`, `head`, `tail` for inspection
- No `rm`, `sudo`, `curl`, or arbitrary commands

### Document Parsing

| Tool | Description |
|------|-------------|
| **parse_pdf** | Extract text from PDF files |
| **parse_docx** | Extract text from Word documents |

### Vision

| Tool | Description |
|------|-------------|
| **analyze_image** | Image analysis via `llama3.2-vision` |

### Task Scheduling

| Tool | Description |
|------|-------------|
| **schedule_task** | Create a recurring AI task |
| **list_tasks** | View scheduled tasks |
| **delete_task** | Remove a scheduled task |

Tasks can:
- Run on a cron schedule
- Execute AI prompts automatically
- Send results via email (SMTP configuration required)
- Be managed via the web dashboard

## Architecture

```
MCP Server (FastMCP + FastAPI)
    |
    +---> File tools (/workspace mount)
    +---> Web tools (httpx requests)
    +---> Terminal tools (subprocess, allowlisted)
    +---> Document tools (PyPDF2, python-docx)
    +---> Scheduler (APScheduler + SQLite)
    +---> Dashboard (static HTML/JS)
```

### Key Files

| File | Purpose |
|------|---------|
| `server.py` | Main FastMCP server with all tool definitions |
| `db.py` | SQLite database for scheduler state |
| `scheduler.py` | APScheduler integration for recurring tasks |
| `benchmark.py` | Performance benchmarking utilities |
| `static/` | Web dashboard for task management |
| `Dockerfile` | Container build configuration |
| `requirements.txt` | Python dependencies |

## Configuration

### Environment Variables

| Variable | Purpose |
|----------|---------|
| `SMTP_HOST` | Email server hostname |
| `SMTP_PORT` | Email server port |
| `SMTP_USER` | Email username |
| `SMTP_PASS` | Email password |
| `EMAIL_FROM` | Sender email address |

### Docker Compose

```yaml
mcp-server:
  build: ./src/mcp_server
  volumes:
    - .:/workspace
    - ./src/mcp_server:/app
  ports:
    - "8002:8000"
  environment:
    - SMTP_HOST=${SMTP_HOST}
    - SMTP_PORT=${SMTP_PORT}
    - SMTP_USER=${SMTP_USER}
    - SMTP_PASS=${SMTP_PASS}
    - EMAIL_FROM=${EMAIL_FROM}
```

## Security

### File Access

- All file operations restricted to `/workspace`
- Path validation prevents directory traversal
- `_validate_path()` called on every file operation

### Command Execution

- Explicit allowlist of permitted commands
- No `shell=True` with user input
- No `sudo`, `rm -rf`, or destructive commands
- Subprocess timeout limits

### Network

- Runs inside Docker network (not exposed to internet by default)
- No authentication required (trust model within Docker network)

## Integration with Open WebUI

Open WebUI can be configured to use the MCP Server as a tool provider, giving the chat AI access to all MCP tools during conversations.

## Related Documentation

- [Architecture](Architecture)
- [Docker Services](Docker-Services)
- [API Reference](API-Reference)
- [Task Scheduler](Task-Scheduler)

---

**Last Updated**: February 6, 2026
