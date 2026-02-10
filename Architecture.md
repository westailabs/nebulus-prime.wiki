# Architecture

Nebulus Prime is a fully containerized AI ecosystem running on Docker Compose with NVIDIA GPU passthrough for local LLM inference.

## System Architecture

```
+---------------------------------------------------------------+
|                     Linux Host (Ubuntu)                        |
|                                                                |
|  nebulus CLI (Click + Rich)                                    |
|    |                                                           |
|    v                                                           |
|  Docker Compose                                                |
|  +-----------------------------------------------------------+|
|  |                  ai-network (bridge)                       ||
|  |                                                            ||
|  |  +-----------+    +-----------+    +-----------+          ||
|  |  |Open WebUI |    | TabbyAPI  |    | ChromaDB  |          ||
|  |  |  :3000    |--->|  :5000    |    |  :8001    |          ||
|  |  | (Svelte)  |    |(ExLlamaV2)|    | (vectors) |          ||
|  |  +-----------+    +-----+-----+    +-----------+          ||
|  |                         |                                  ||
|  |                   NVIDIA GPU                               ||
|  |                   (Container Toolkit)                      ||
|  |                                                            ||
|  |  +-----------+    +-----------+                           ||
|  |  |MCP Server |    |  Dozzle   |                           ||
|  |  |  :8002    |    |  :8888    |                           ||
|  |  |(FastMCP)  |    |  (logs)   |                           ||
|  |  +-----------+    +-----------+                           ||
|  +-----------------------------------------------------------+|
|                                                                |
|  Ansible (provisioning) | Terraform (cloud deploy)            |
+---------------------------------------------------------------+
```

## Service Details

### TabbyAPI (LLM Inference)

- **Image**: `ghcr.io/theroyallab/tabbyapi:latest`
- **Port**: 5000
- **Runtime**: ExLlamaV2 on NVIDIA GPU
- **API**: OpenAI-compatible `/v1/chat/completions`
- **Config**: `config/tabby/config.yml`
- **Models**: `./models/` directory (mounted into container)
- **Features**: Model hot-loading/unloading, quantized inference (EXL2), batched requests

### Open WebUI (Frontend)

- **Image**: `ghcr.io/open-webui/open-webui:main`
- **Port**: 3000
- **Backend**: Points to TabbyAPI via `OPENAI_API_BASE_URL`
- **Storage**: `webui_data` Docker volume (persistent)
- **Auth**: First user created becomes admin

### ChromaDB (Vector Database)

- **Image**: `chromadb/chroma:latest`
- **Port**: 8001
- **Storage**: `chroma_data` Docker volume (persistent)
- **Mode**: HTTP server (accessible by all services on ai-network)
- **Use cases**: Long-term memory, semantic search, RAG embeddings

### MCP Server (Tool Server)

- **Build**: `./src/mcp_server/Dockerfile`
- **Port**: 8002
- **Framework**: FastMCP / FastAPI
- **Volumes**: Workspace mounted at `/workspace` for file operations
- **Features**: File ops, web search, terminal access, document parsing, task scheduling
- **Environment**: SMTP config for email delivery
- **Core tools**: 10 tools imported from `nebulus_core.mcp` (pending downstream migration)
- **Prime-only tools**: Task scheduler (3 tools), LTM REST API, dashboard

### Dozzle (Log Viewer)

- **Image**: `amir20/dozzle:latest`
- **Port**: 8888
- **Access**: Docker socket (read-only) for container log streaming
- **Resources**: Limited to 0.5 CPU, 512MB RAM

## Network Architecture

All services run on the `ai-network` bridge network. This provides:
- Service-to-service communication by container name
- Isolated network namespace
- External access only through published ports

```
External Access:
  :3000  --> Open WebUI
  :5000  --> TabbyAPI (API docs at /docs)
  :8001  --> ChromaDB
  :8002  --> MCP Server
  :8888  --> Dozzle

Internal (ai-network):
  Open WebUI --> tabby:5000 (inference)
  MCP Server --> chromadb:8000 (vectors)
  Gantry     --> tabby:5000, chromadb:8000 (via external network)
```

## Data Persistence

| Data | Storage | Path |
|------|---------|------|
| LLM Models | Host directory | `./models/` |
| TabbyAPI config | Host directory | `./config/tabby/` |
| ChromaDB vectors | Docker volume | `chroma_data` |
| Open WebUI data | Docker volume | `webui_data` |
| MCP workspace | Host directory | `./` (project root) |
| Knowledge graphs | Host directory | `./data/` |
| Backups | Host directory | `./backups/` |

## Platform Adapter

Nebulus Prime registers with nebulus-core via the platform adapter protocol:

```python
# nebulus_prime/adapter.py
class PrimeAdapter:
    platform_name = "prime"
    llm_base_url = "http://localhost:5000/v1"
    chroma_settings = {"mode": "http", "host": "localhost", "port": 8001}
    default_model = "Meta-Llama-3.1-8B-Instruct-exl2"
    mcp_settings = {"workspace_path": Path("/workspace"), "server_name": "Black Box Tools"}
```

This allows the `nebulus` CLI to auto-detect the platform and manage services accordingly.

## Resource Allocation

| Service | CPU Limit | Memory Limit | GPU |
|---------|-----------|-------------|-----|
| TabbyAPI | unlimited | unlimited | 1x NVIDIA |
| Open WebUI | 1.0 | 2G | - |
| ChromaDB | 2.0 | 2G | - |
| MCP Server | 1.0 | 1G | - |
| Dozzle | 0.5 | 512M | - |

## Gantry Integration

[Nebulus Gantry](https://github.com/jlwestsr/nebulus-gantry) connects to Prime's Docker network:

```yaml
networks:
  nebulus:
    external: true
    name: nebulus-prime_ai-network
```

This gives Gantry direct access to TabbyAPI and ChromaDB without port forwarding.

## Related Documentation

- [Docker Services](Docker-Services)
- [Setup and Installation](Setup-and-Installation)
- [CLI Reference](CLI-Reference)
- [Ansible Automation](Ansible-Automation)

---

**Last Updated**: February 9, 2026
