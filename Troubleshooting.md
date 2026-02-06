# Troubleshooting

Common issues and solutions for Nebulus Prime.

## Service Issues

### TabbyAPI won't start

**Symptoms**: Container exits immediately or restarts in a loop.

```bash
# Check logs
docker compose logs tabby

# Common causes:
# 1. Model not found
ls models/  # Ensure model directory exists

# 2. Config error
cat config/tabby/config.yml  # Verify model_dir path

# 3. GPU not available
nvidia-smi  # Check GPU is accessible
docker run --rm --gpus all nvidia/cuda:12.0.0-base-ubuntu22.04 nvidia-smi
```

### Open WebUI shows "No models available"

**Cause**: Open WebUI can't reach TabbyAPI.

```bash
# Check TabbyAPI is running
curl http://localhost:5000/v1/models

# Check from within Docker network
docker compose exec open-webui curl http://tabby:5000/v1/models

# Restart Open WebUI
docker compose restart open-webui
```

### ChromaDB connection refused

```bash
# Check ChromaDB is running
docker compose ps chromadb
curl http://localhost:8001/api/v1/heartbeat

# Restart
docker compose restart chromadb
```

### MCP Server errors

```bash
# Check logs
docker compose logs mcp-server

# Rebuild after code changes
docker compose up --build mcp-server

# Check workspace mount
docker compose exec mcp-server ls /workspace
```

## GPU Issues

### "NVIDIA Container Runtime not found"

```bash
# Install NVIDIA Container Toolkit
sudo apt-get install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

### Out of VRAM

**Symptoms**: TabbyAPI crashes with CUDA OOM errors.

Solutions:
1. Use a smaller model or lower quantization
2. Reduce context length in `config/tabby/config.yml`
3. Close other GPU-using applications
4. Check VRAM usage: `nvidia-smi`

### Wrong GPU selected

```bash
# Set specific GPU in docker-compose.yml
deploy:
  resources:
    reservations:
      devices:
        - driver: nvidia
          device_ids: ['0']  # Use GPU 0
          capabilities: [gpu]
```

## Network Issues

### Port already in use

```bash
# Find what's using the port
sudo lsof -i :5000

# Kill the process
sudo kill -9 <PID>

# Or change the port in docker-compose.yml
ports:
  - "5001:5000"  # Changed external port
```

### Services can't communicate

```bash
# Check network
docker network ls
docker network inspect nebulus-prime_ai-network

# Verify services are on the same network
docker compose ps
```

### Gantry can't connect to Prime

```bash
# Ensure the external network exists
docker network ls | grep ai-network

# If missing, start Prime first
cd nebulus-prime
docker compose up -d

# Then start Gantry
cd ../nebulus-gantry
docker compose up -d
```

## Docker Issues

### Containers won't stop

```bash
# Force stop
docker compose down --remove-orphans

# Nuclear option (stops ALL containers)
docker stop $(docker ps -q)
```

### Disk space full

```bash
# Clean up Docker resources
./scripts/docker_maintain.sh

# Or manually
docker system prune -f
docker volume prune -f
docker image prune -f
```

### Stale containers after rebuild

```bash
# Remove and recreate
docker compose down
docker compose up -d --build
```

## Python Environment Issues

### ModuleNotFoundError

```bash
# Ensure venv is activated
source venv/bin/activate
which python  # Should point to venv

# Reinstall
pip install -e ".[dev]"
```

### Pre-commit hooks failing

```bash
# Update hooks
pre-commit autoupdate

# Run manually to see errors
pre-commit run --all-files

# Common fix: re-stage files after auto-fixes
git add -A
git commit
```

### Tests failing

```bash
# Run with verbose output
pytest -v

# Run specific failing test
pytest tests/test_specific.py::test_function -v

# Check pytest config in pyproject.toml
```

## Data Issues

### Lost conversation history

Open WebUI data is stored in a Docker volume. If the volume was deleted:

```bash
# Check if volume exists
docker volume ls | grep webui

# Restore from backup
nebulus restore
```

### ChromaDB data corruption

```bash
# Stop ChromaDB
docker compose stop chromadb

# Remove volume (WARNING: deletes all vectors)
docker volume rm nebulus-prime_chroma_data

# Restart (creates fresh database)
docker compose up -d chromadb
```

### Backup and restore

```bash
# Create backup
nebulus backup
# Saves to ./backups/ with timestamp

# Restore
nebulus restore
# Lists available backups and prompts for selection
```

## Getting Help

- **Logs first**: Always check `docker compose logs <service>` before escalating
- **Status check**: Run `nebulus status` for a quick health overview
- **Issues**: [GitHub Issues](https://github.com/jlwestsr/nebulus-prime/issues)
- **Dozzle**: Visit http://localhost:8888 for real-time log monitoring

## Related Documentation

- [Setup and Installation](Setup-and-Installation)
- [Docker Services](Docker-Services)
- [Architecture](Architecture)

---

**Last Updated**: February 6, 2026
