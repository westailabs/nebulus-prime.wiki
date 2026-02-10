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

## Core Migration (2026-02-09)

10 of the 13 MCP tools have been migrated upstream to `nebulus_core.mcp` as platform-agnostic implementations. Prime's MCP server should be refactored to import from core instead of defining tools locally.

### What Moved to Core

| Tool | Core Module |
|------|-------------|
| `list_directory` | `nebulus_core.mcp.tools.filesystem` |
| `read_file` | `nebulus_core.mcp.tools.filesystem` |
| `write_file` | `nebulus_core.mcp.tools.filesystem` |
| `edit_file` | `nebulus_core.mcp.tools.filesystem` |
| `search_web` | `nebulus_core.mcp.tools.search` |
| `search_code` | `nebulus_core.mcp.tools.search` |
| `scrape_url` | `nebulus_core.mcp.tools.web` |
| `read_pdf` | `nebulus_core.mcp.tools.documents` |
| `read_docx` | `nebulus_core.mcp.tools.documents` |
| `run_command` | `nebulus_core.mcp.tools.shell` |

### What Stays in Prime

- `schedule_task`, `list_scheduled_tasks`, `delete_scheduled_task` (scheduler tools)
- LTM REST API endpoints (`/api/conversations/*`, `/api/users/*/preferences`)
- Task management REST API (`/api/tasks/*`)
- Web dashboard (`static/`)
- Docker configuration, SMTP environment variables

### Downstream Refactor Pattern

Once the migration is applied, `server.py` should look like:

```python
from pathlib import Path
from nebulus_core.mcp import create_server, MCPConfig

# Create server with core tools pre-registered
config = MCPConfig(
    workspace_path=Path("/workspace"),
    server_name="Black Box Tools",
)
mcp = create_server(config)

# Add Prime-specific scheduler tools on top
@mcp.tool()
def schedule_task(title: str, prompt: str, schedule_cron: str, recipients_str: str) -> str:
    """Schedule a recurring task that emails a report."""
    recipients = [r.strip() for r in recipients_str.split(",") if r.strip()]
    return scheduler.add_task(title, prompt, schedule_cron, recipients)

@mcp.tool()
def list_scheduled_tasks() -> str:
    """List all currently scheduled automated tasks."""
    return scheduler.list_tasks()

@mcp.tool()
def delete_scheduled_task(job_id: str) -> str:
    """Delete a scheduled task by its Job ID."""
    return scheduler.delete_task(job_id)

# Expose app with REST routes and dashboard
app = mcp.sse_app()
# ... add LTM and task API routes as before ...
```

### Cleanup Steps

1. Remove tool function definitions from `server.py` (filesystem, search, web, documents, shell)
2. Remove `_validate_path()` helper (now in `nebulus_core.mcp.tools.filesystem`)
3. Remove `_search_google_api`, `_search_ddg`, `_search_google_fallback` helpers
4. Update `requirements.txt` — remove `selectolax`, `pypdf`, `python-docx`, `duckduckgo-search` (now provided by core)
5. Add `mcp_settings` property to `PrimeAdapter`
6. Update tests to use core's tool functions instead of local imports

### PrimeAdapter Update

```python
@property
def mcp_settings(self) -> dict:
    return {
        "workspace_path": Path("/workspace"),
        "server_name": "Black Box Tools",
    }
```

### Core Documentation

See the [nebulus-core MCP Tool Server wiki](https://github.com/jlwestsr/nebulus-core/wiki/MCP-Tool-Server) for full API reference and configuration details.

## Related Documentation

- [Architecture](Architecture)
- [Docker Services](Docker-Services)
- [API Reference](API-Reference)
- [Task Scheduler](Task-Scheduler)

---

**Last Updated**: February 9, 2026
