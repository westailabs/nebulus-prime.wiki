# Development Guide

How to set up a development environment, run tests, and contribute to Nebulus Prime.

## Setup

### 1. Clone and Install

```bash
git clone https://github.com/jlwestsr/nebulus-prime.git
cd nebulus-prime

python3 -m venv venv
source venv/bin/activate
pip install -e ".[dev]"
```

### 2. Install Pre-Commit Hooks

```bash
pre-commit install
```

Hooks run automatically on every commit:
- trailing-whitespace
- end-of-file-fixer
- check-yaml
- check-added-large-files
- black (formatting)
- flake8 (linting)
- ansible-lint
- markdownlint
- pytest

## Project Structure

```
src/
  cli.py                # CLI entry point (Click + Rich)
  core/
    memory/             # Memory system integration
  mcp_server/           # Custom MCP tool server
    server.py           # FastMCP server with all tools
    db.py               # SQLite for scheduler
    scheduler.py        # APScheduler task scheduling
    benchmark.py        # Performance benchmarking
    static/             # Dashboard web UI
nebulus_prime/
  adapter.py            # Platform adapter for nebulus-core
  __init__.py
  memory/               # Prime-specific memory modules
tests/                  # pytest test suite
ansible/                # Infrastructure playbooks
terraform/              # Cloud provisioning (GCP/AWS/Azure)
scripts/
  run_tests.sh          # Full test and lint runner
  create_worktree.sh    # Git worktree helper
  docker_maintain.sh    # Docker cleanup utility
docs/                   # Feature specs, plans, insights
config/                 # Service configuration files
```

## Coding Standards

### Python

- **Python 3.12+**
- **Type hints** on ALL function signatures
- **Google-style docstrings** on all public functions
- **Black** formatting (line-length 88)
- **Flake8** linting (zero errors)
- **Security**: `_validate_path()` for file ops, explicit allowlists for subprocess

### Example

```python
def process_document(file_path: str, chunk_size: int = 2000) -> list[str]:
    """Split a document into chunks for embedding.

    Args:
        file_path: Path to the document file.
        chunk_size: Maximum characters per chunk.

    Returns:
        List of text chunks.

    Raises:
        FileNotFoundError: If the file doesn't exist.
    """
    ...
```

## Testing

### Run Tests

```bash
source venv/bin/activate

# Run all tests
pytest

# Verbose output
pytest -v

# Specific test file
pytest tests/test_mcp_server.py

# With coverage
pytest --cov=src --cov-report=html

# Full pre-commit suite
pre-commit run --all-files

# Or use the script
./scripts/run_tests.sh
```

### Test Configuration

Tests are configured in `pyproject.toml`:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["src", "mcp_server"]
```

## Git Workflow

### Branching

```bash
# Always branch from develop
git checkout develop
git pull origin develop
git checkout -b feat/new-feature

# Work, commit (conventional commits)
git add -A
git commit -m "feat: add new feature"

# Merge back
git checkout develop
git merge --no-ff feat/new-feature
git branch -d feat/new-feature

# Push (with approval)
git push origin develop
```

### Rules

- **Never commit directly to `main` or `develop`**
- **Branch prefixes**: `feat/`, `fix/`, `docs/`, `chore/`
- **Feature branches are local only** — never push them
- **Only `develop` and `main` exist on the remote**
- **Conventional commits**: `feat:`, `fix:`, `docs:`, `chore:`

### Parallel Development with Worktrees

```bash
# Create an isolated worktree
./scripts/create_worktree.sh feat/my-feature ../prime-worktree

# Work in the worktree (shares venv)
cd ../prime-worktree
source ../nebulus-prime/venv/bin/activate
```

## Docker Development

### Rebuild after code changes

```bash
# Rebuild specific service
docker compose up --build mcp-server

# Full rebuild
docker compose up --build

# Clean rebuild (no cache)
docker compose build --no-cache
```

### Docker maintenance

```bash
# Clean up unused resources
./scripts/docker_maintain.sh
```

## Adding New MCP Tools

1. Define the tool function in `src/mcp_server/server.py`
2. Add the `@mcp.tool()` decorator
3. Include type hints and docstring
4. Add security validation if handling files or commands
5. Write tests in `tests/`
6. Update MCP Server wiki page

## Infrastructure Changes

Follow the **Ansible-first** policy:

```bash
# Never run manual apt/pip commands
# Instead, add to ansible/setup.yml

# Apply changes
ansible-playbook ansible/setup.yml

# Verify
ansible-playbook ansible/verify.yml
```

## Related Documentation

- [Architecture](Architecture)
- [MCP Server](MCP-Server)
- [CLI Reference](CLI-Reference)
- [Troubleshooting](Troubleshooting)

---

**Last Updated**: February 6, 2026
