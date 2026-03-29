# karpathy/autoresearch — 48GB GPU OOM Fix

## Problem
`uv run train.py` OOMs on 48GB GPU. Defaults are tuned for H100 (80GB).

## Changes Required in `train.py`

### 1. GPTConfig dataclass (near top of file)

Find and change:
```python
@dataclass
class GPTConfig:
    sequence_len: int = 2048   # → 256
    vocab_size: int = 32768    # → 256
    n_layer: int = 12          # → 4
    n_head: int = 6
    n_kv_head: int = 6
    n_embd: int = 768
    window_pattern: str = "SSSL"  # → "L"
```

### 2. Batch size constants (search for `TOTAL_BATCH_SIZE`)

Find and change:
```python
TOTAL_BATCH_SIZE = 2**19  # ~524K tokens → 2**14 (~16K)
DEVICE_BATCH_SIZE = 128    # reduce to 8 or 4 if still OOM
```

## Summary of Changes

| Parameter | Default | 48GB Target |
|-----------|---------|-------------|
| `sequence_len` | 2048 | 256 |
| `vocab_size` | 32768 | 256 |
| `n_layer` | 12 | 4 |
| `window_pattern` | "SSSL" | "L" |
| `TOTAL_BATCH_SIZE` | 2^19 (~524K) | 2^14 (~16K) |
| `DEVICE_BATCH_SIZE` | 128 | 8 (lower if still OOM) |

These changes trade training speed for memory — the autoregressive agent loop will still function, just with a smaller model and shorter context window.
