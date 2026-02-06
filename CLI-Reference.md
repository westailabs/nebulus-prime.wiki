# CLI Reference

The `nebulus` CLI provides unified management of all Nebulus Prime services.

## Installation

The CLI is installed automatically with the project:

```bash
pip install -e ".[dev]"
nebulus --help
```

Or run directly:

```bash
python nebulus.py --help
```

## Commands

### Service Management

#### `nebulus up`

Start all Docker Compose services.

```bash
nebulus up
```

#### `nebulus down`

Stop all services.

```bash
nebulus down
```

#### `nebulus status`

Show service health dashboard with Rich-formatted output.

```bash
nebulus status
```

Displays: service name, port, status (running/stopped), uptime, resource usage.

#### `nebulus restart [service]`

Restart one or all services.

```bash
nebulus restart          # Restart all
nebulus restart tabby    # Restart TabbyAPI only
```

#### `nebulus logs [service]`

Stream service logs.

```bash
nebulus logs             # All services
nebulus logs tabby       # TabbyAPI only
nebulus logs --follow    # Follow/tail mode
```

### Model Management

#### `nebulus model list`

List downloaded models in the `./models/` directory.

```bash
nebulus model list
```

#### `nebulus model get <model-name>`

Download a specific model from Hugging Face.

```bash
nebulus model get bartowski/Meta-Llama-3.1-8B-Instruct-exl2
```

### Data Management

#### `nebulus backup`

Backup data volumes (ChromaDB, Open WebUI data, knowledge graphs).

```bash
nebulus backup
```

Backups are stored in `./backups/` with timestamps.

#### `nebulus restore`

Restore from a backup.

```bash
nebulus restore
```

### Memory

#### `nebulus memory status`

Show memory system status (ChromaDB collections, knowledge graph stats).

```bash
nebulus memory status
```

#### `nebulus memory consolidate`

Run LLM-powered memory consolidation to compress and organize stored memories.

```bash
nebulus memory consolidate
```

## Platform Auto-Detection

The `nebulus` CLI uses nebulus-core's platform detection to automatically identify that it's running on Linux and load the Prime adapter. This means:

- `nebulus up` runs `docker compose up -d`
- `nebulus status` checks Docker container health
- `nebulus logs` streams Docker container logs

On macOS (Edge), the same commands use PM2 instead.

## Examples

### Daily Workflow

```bash
# Start your day
nebulus up
nebulus status

# Check what models are loaded
nebulus model list

# Stream logs while working
nebulus logs --follow

# End of day
nebulus down
```

### Troubleshooting

```bash
# Service won't start
nebulus logs tabby
nebulus restart tabby

# Check overall health
nebulus status

# Full restart
nebulus down
nebulus up
```

## Related Documentation

- [Setup and Installation](Setup-and-Installation)
- [Docker Services](Docker-Services)
- [Models](Models)

---

**Last Updated**: February 6, 2026
