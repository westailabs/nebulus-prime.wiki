# Setup and Installation

## Prerequisites

### Hardware

- **GPU**: NVIDIA GPU with CUDA support (recommended: RTX 3090, 4090, A5000+)
- **VRAM**: 8GB minimum, 24GB+ recommended
- **RAM**: 32GB+ system memory
- **Storage**: 100GB+ SSD for models

### Software

- **OS**: Ubuntu 22.04+ or compatible Linux distribution
- **Docker**: Docker Engine + Docker Compose v2
- **NVIDIA**: NVIDIA Container Toolkit (for GPU passthrough)
- **Python**: 3.12+

## Installation Steps

### 1. Install NVIDIA Container Toolkit

```bash
# Add repository
distribution=$(. /etc/os-release; echo $ID$VERSION_ID)
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/$distribution/libnvidia-container.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

# Install
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker

# Verify
docker run --rm --gpus all nvidia/cuda:12.0.0-base-ubuntu22.04 nvidia-smi
```

### 2. Clone the Repository

```bash
git clone https://github.com/jlwestsr/nebulus-prime.git
cd nebulus-prime
```

### 3. Set Up Python Environment

```bash
python3 -m venv venv
source venv/bin/activate
pip install -e ".[dev]"
```

### 4. Configure Environment

```bash
# Copy example config
cp .env.example .env

# Edit with your settings
# - SMTP settings for email features
# - Any custom port overrides
```

### 5. Download Models

```bash
# Using the CLI
nebulus model get bartowski/Meta-Llama-3.1-8B-Instruct-exl2

# Or manually place EXL2 models in ./models/
```

### 6. Start Services

```bash
# Start everything
docker compose up -d

# Or use the CLI
nebulus up
```

### 7. Verify

```bash
# Check service status
nebulus status

# Or manually
docker compose ps

# Test endpoints
curl http://localhost:5000/v1/models    # TabbyAPI
curl http://localhost:8001/api/v1/heartbeat  # ChromaDB
curl http://localhost:8002/docs         # MCP Server
```

### 8. Access

| Service | URL |
|---------|-----|
| **Open WebUI** | http://localhost:3000 |
| **TabbyAPI Docs** | http://localhost:5000/docs |
| **MCP Server** | http://localhost:8002 |
| **ChromaDB** | http://localhost:8001 |
| **Dozzle (Logs)** | http://localhost:8888 |

**First-time setup**: The first Open WebUI account created becomes the admin.

## Ansible Setup (Automated)

For fully automated provisioning:

```bash
# Run the setup playbook
ansible-playbook ansible/setup.yml

# Verify everything is configured
ansible-playbook ansible/verify.yml
```

The Ansible playbooks handle:
- System package installation
- Docker and NVIDIA toolkit setup
- Python environment configuration
- Service deployment

## Troubleshooting

### GPU not detected

```bash
# Check NVIDIA driver
nvidia-smi

# Check Container Toolkit
docker run --rm --gpus all nvidia/cuda:12.0.0-base-ubuntu22.04 nvidia-smi

# Restart Docker after toolkit install
sudo systemctl restart docker
```

### TabbyAPI won't start

```bash
# Check logs
docker compose logs tabby

# Common issue: model not found
# Ensure model is in ./models/ directory
ls models/

# Ensure config points to correct model
cat config/tabby/config.yml
```

### Port conflicts

```bash
# Check what's using a port
sudo lsof -i :5000

# Kill conflicting process or change ports in docker-compose.yml
```

### Out of VRAM

Reduce model quantization or use a smaller model:
- `Phi-3.5-mini-instruct-exl2` needs ~4GB VRAM
- `Meta-Llama-3.1-8B-Instruct-exl2` (8bpw) needs ~10GB VRAM
- `Qwen2.5-Coder-14B-Instruct-exl2` (4.25bpw) needs ~10GB VRAM

## Related Documentation

- [Docker Services](Docker-Services)
- [Models](Models)
- [CLI Reference](CLI-Reference)
- [Ansible Automation](Ansible-Automation)

---

**Last Updated**: February 6, 2026
