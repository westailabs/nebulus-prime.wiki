# Docker Services

All Nebulus Prime services run as Docker containers orchestrated by Docker Compose.

## Service Configuration

### docker-compose.yml

```yaml
services:
  tabby:         # LLM inference (ExLlamaV2, NVIDIA GPU)
  open-webui:    # Chat frontend (Svelte)
  chromadb:      # Vector database
  mcp-server:    # Tool server (FastMCP)
  dozzle:        # Log viewer

networks:
  ai-network:    # Internal bridge network

volumes:
  chroma_data:   # ChromaDB persistence
  webui_data:    # Open WebUI persistence
```

## Service Details

### TabbyAPI

| Setting | Value |
|---------|-------|
| Image | `ghcr.io/theroyallab/tabbyapi:latest` |
| Port | 5000 |
| GPU | NVIDIA (all devices) |
| Config | `./config/tabby/config.yml` mounted to `/app/config.yml` |
| Models | `./models/` mounted to `/app/models` |
| Restart | unless-stopped |

**Key features:**
- ExLlamaV2 inference engine
- EXL2 quantized model support
- Model hot-loading and unloading
- OpenAI-compatible API (`/v1/chat/completions`, `/v1/models`)
- Configurable context length, batch size, temperature

### Open WebUI

| Setting | Value |
|---------|-------|
| Image | `ghcr.io/open-webui/open-webui:main` |
| Port | 3000 |
| Backend | `http://tabby:5000/v1` |
| Data | `webui_data` Docker volume |
| Resources | 1 CPU, 2G RAM |

**Key features:**
- Chat interface with Markdown rendering
- Multi-model support
- Conversation history
- File uploads
- First user becomes admin

### ChromaDB

| Setting | Value |
|---------|-------|
| Image | `chromadb/chroma:latest` |
| Port | 8001 (maps to internal 8000) |
| Data | `chroma_data` Docker volume |
| Mode | Persistent (`IS_PERSISTENT=TRUE`) |
| Resources | 2 CPUs, 2G RAM |

**Key features:**
- HTTP API for vector operations
- Persistent storage across restarts
- Used by MCP server, Gantry, and CLI for memory/RAG
- Accessible by all services on `ai-network`

### MCP Server

| Setting | Value |
|---------|-------|
| Build | `./src/mcp_server/Dockerfile` |
| Port | 8002 (maps to internal 8000) |
| Workspace | Project root mounted at `/workspace` |
| Resources | 1 CPU, 1G RAM |

**Key features:**
- File operations (read, write, edit, search)
- Web search (DuckDuckGo)
- URL scraping and content extraction
- Safe terminal command execution
- Document parsing (PDF, DOCX)
- Task scheduling with email delivery
- Web dashboard for task management

### Dozzle

| Setting | Value |
|---------|-------|
| Image | `amir20/dozzle:latest` |
| Port | 8888 (maps to internal 8080) |
| Docker Socket | `/var/run/docker.sock` (read-only) |
| Resources | 0.5 CPU, 512M RAM |

**Key features:**
- Real-time Docker log streaming
- Multi-container log aggregation
- Search and filter
- No persistent storage needed

## Common Operations

### Start all services

```bash
docker compose up -d
# or
nebulus up
```

### Stop all services

```bash
docker compose down
# or
nebulus down
```

### Restart a specific service

```bash
docker compose restart tabby
# or
nebulus restart tabby
```

### View logs

```bash
docker compose logs -f tabby
# or
nebulus logs tabby
# or visit http://localhost:8888 (Dozzle)
```

### Rebuild after code changes

```bash
# Rebuild MCP server (custom Dockerfile)
docker compose up --build mcp-server

# Rebuild all
docker compose up --build
```

### Check status

```bash
docker compose ps
# or
nebulus status
```

## Logging Configuration

All services use JSON file logging with rotation:

```yaml
logging:
  driver: "json-file"
  options:
    max-size: "10m"
    max-file: "3"
```

This limits each service to 30MB of logs (3 x 10MB files).

## Network

The `ai-network` bridge network allows inter-service communication:

```
tabby:5000      <-- Open WebUI connects here
chromadb:8000   <-- MCP Server, Gantry connect here
```

Gantry joins this network externally:
```yaml
networks:
  nebulus:
    external: true
    name: nebulus-prime_ai-network
```

## Volumes

| Volume | Service | Purpose |
|--------|---------|---------|
| `chroma_data` | ChromaDB | Vector embeddings |
| `webui_data` | Open WebUI | User data, conversations |
| `./models/` | TabbyAPI | LLM model files (bind mount) |
| `./config/tabby/` | TabbyAPI | Configuration (bind mount) |
| `./` | MCP Server | Workspace for file tools (bind mount) |

## Related Documentation

- [Architecture](Architecture)
- [Setup and Installation](Setup-and-Installation)
- [MCP Server](MCP-Server)
- [Troubleshooting](Troubleshooting)

---

**Last Updated**: February 6, 2026
