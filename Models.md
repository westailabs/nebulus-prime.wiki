# Models

Nebulus Prime uses TabbyAPI with ExLlamaV2 for LLM inference on NVIDIA GPUs. Models are stored locally in the `./models/` directory.

## Recommended Models

| Model | Parameters | Quant | VRAM | Use Case |
|-------|-----------|-------|------|----------|
| `bartowski/Meta-Llama-3.1-8B-Instruct-exl2` | 8B | 8.0 bpw | ~10GB | General chat, instruction following |
| `bartowski/Qwen2.5-Coder-14B-Instruct-exl2` | 14B | 4.25 bpw | ~10GB | Code generation, programming tasks |
| `bartowski/Phi-3.5-mini-instruct-exl2` | 3.8B | varies | ~4GB | Lightweight, fast responses |

## Understanding Quantization

ExLlamaV2 uses **EXL2** quantization format with bits-per-weight (bpw):

| bpw | Quality | VRAM Usage | Speed |
|-----|---------|------------|-------|
| 2.0 | Low | Minimal | Fastest |
| 3.0 | Fair | Low | Fast |
| 4.0-4.5 | Good | Moderate | Balanced |
| 6.0 | Very Good | Higher | Slower |
| 8.0 | Near-original | High | Slowest |

**Rule of thumb**: Higher bpw = better quality but more VRAM needed.

## Managing Models

### Download a Model

```bash
# Using the CLI
nebulus model get bartowski/Meta-Llama-3.1-8B-Instruct-exl2

# Or manually with huggingface-cli
huggingface-cli download bartowski/Meta-Llama-3.1-8B-Instruct-exl2 --local-dir ./models/Meta-Llama-3.1-8B-Instruct-exl2
```

### List Downloaded Models

```bash
nebulus model list

# Or check the directory
ls models/
```

### Configure Default Model

Edit `config/tabby/config.yml`:

```yaml
model:
  model_dir: models/Meta-Llama-3.1-8B-Instruct-exl2
  max_seq_len: 8192
```

### Switch Models at Runtime

TabbyAPI supports hot-loading models via its API:

```bash
# List loaded models
curl http://localhost:5000/v1/models

# Load a different model (via TabbyAPI admin API)
curl -X POST http://localhost:5000/v1/model/load \
  -H "Content-Type: application/json" \
  -d '{"model_dir": "models/Qwen2.5-Coder-14B-Instruct-exl2"}'
```

Gantry's admin panel also provides a UI for model switching.

## VRAM Planning

| GPU | VRAM | Recommended Models |
|-----|------|--------------------|
| RTX 3060 | 12GB | 8B models at 4-6 bpw |
| RTX 3090 | 24GB | 14B at 4 bpw, 8B at 8 bpw |
| RTX 4090 | 24GB | 14B at 4 bpw, 8B at 8 bpw |
| A5000 | 24GB | 14B at 4 bpw, 8B at 8 bpw |
| A6000 | 48GB | 30B+ models, multiple models loaded |

**Tip**: Leave 2-3GB VRAM headroom for KV cache and context window.

## Model Directory Structure

```
models/
+-- Meta-Llama-3.1-8B-Instruct-exl2/
|   +-- config.json
|   +-- tokenizer.json
|   +-- *.safetensors
+-- Qwen2.5-Coder-14B-Instruct-exl2/
    +-- config.json
    +-- tokenizer.json
    +-- *.safetensors
```

Each model directory contains the full model files from Hugging Face.

## Related Documentation

- [Setup and Installation](Setup-and-Installation)
- [Docker Services](Docker-Services)
- [Architecture](Architecture)

---

**Last Updated**: February 6, 2026
