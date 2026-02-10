# Nebulus Prime Wiki

Welcome to the **Nebulus Prime** documentation. Prime is a production-grade, containerized local AI ecosystem for Linux with NVIDIA GPU inference.

**Core principles:** Linux-native, privacy-first (all data local), Ansible-first (no manual infra config), Docker Compose orchestration.

## Quick Links

### Getting Started
- [Setup and Installation](Setup-and-Installation)
- [Quick Start](Quick-Start)
- [Models](Models)

### Features
- [MCP Server](MCP-Server) - Extended AI tool capabilities
- [Long-Term Memory](Long-Term-Memory) - ChromaDB + knowledge graphs
- [CLI Reference](CLI-Reference) - The `nebulus` command
- [Task Scheduler](Task-Scheduler) - Automated AI workflows

### Infrastructure
- [Docker Services](Docker-Services) - Container architecture
- [Architecture](Architecture) - System design
- [Ansible Automation](Ansible-Automation) - Infrastructure management
- [Terraform](Terraform) - Cloud provisioning

### Development
- [Development Guide](Development-Guide) - Contributing and coding standards
- [API Reference](API-Reference) - MCP server endpoints
- [Troubleshooting](Troubleshooting) - Common issues and solutions

## Service Overview

| Service | Port | Technology | Purpose |
|---------|------|-----------|---------|
| **Open WebUI** | 3000 | Svelte/SvelteKit | Chat interface and model management |
| **TabbyAPI** | 5000 | ExLlamaV2 | Local LLM inference (NVIDIA GPU) |
| **ChromaDB** | 8001 | ChromaDB | Persistent vector embeddings |
| **MCP Server** | 8002 | FastMCP/FastAPI | Extended AI tool capabilities |
| **Dozzle** | 8888 | Dozzle | Real-time Docker log viewer |

## Architecture at a Glance

```
+-------------------------------------------------------------+
|                    Docker Compose Stack                       |
|                                                               |
|  +-------------+  +-------------+  +-------------+          |
|  | Open WebUI  |  |  TabbyAPI   |  |  ChromaDB   |          |
|  | Port 3000   |  |  Port 5000  |  |  Port 8001  |          |
|  | (Frontend)  |->| (Inference) |  |  (Vectors)  |          |
|  +-------------+  +------+------+  +-------------+          |
|                          |                                    |
|                    NVIDIA GPU                                 |
|                    (ExLlamaV2)                                |
|                                                               |
|  +-------------+  +-------------+                            |
|  | MCP Server  |  |   Dozzle    |                            |
|  | Port 8002   |  |  Port 8888  |                            |
|  | (Tools)     |  |  (Logs)     |                            |
|  +-------------+  +-------------+                            |
|                                                               |
|  All on ai-network bridge - all data stays local             |
+-------------------------------------------------------------+
```

## Recommended Models

| Model | Use Case | Quantization |
|-------|----------|-------------|
| `Meta-Llama-3.1-8B-Instruct-exl2` | General Chat | 8.0 bpw |
| `Qwen2.5-Coder-14B-Instruct-exl2` | Coding Agent | 4.25 bpw |
| `Phi-3.5-mini-instruct-exl2` | Lightweight | varies |

## Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Frontend** | Open WebUI | Chat interface and model management |
| **Inference** | TabbyAPI (ExLlamaV2) | Local LLM runtime (NVIDIA GPU) |
| **Vector DB** | ChromaDB | Persistent embeddings storage |
| **Tools** | MCP Server (FastMCP via nebulus-core) | Extended AI capabilities |
| **Monitoring** | Dozzle | Real-time Docker log viewer |
| **Automation** | Ansible | Configuration management |
| **Infrastructure** | Terraform | Cloud provisioning (GCP/AWS/Azure) |
| **CLI** | Click + Rich | Unified management tool |
| **Testing** | pytest | Unit and integration tests |

## Related Projects

| Project | Description |
|---------|-------------|
| [Nebulus Core](https://github.com/jlwestsr/nebulus-core) | Shared Python library and CLI framework |
| [Nebulus Edge](https://github.com/jlwestsr/nebulus-edge) | macOS deployment (MLX, Apple Silicon) |
| [Nebulus Gantry](https://github.com/jlwestsr/nebulus-gantry) | Full-stack React/FastAPI chat UI |

---

**Last Updated**: February 9, 2026
**License**: MIT
