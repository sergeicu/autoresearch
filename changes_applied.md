# Changes Applied on Branch `48gb_test`

## Summary

Applied patch from `autoresearch_48gb_patch.md` to reduce memory usage for 48GB GPUs.

## Changes in `train.py`

### 1. GPTConfig dataclass defaults (lines 32-40)

| Parameter | Original | Changed To |
|-----------|----------|------------|
| `sequence_len` | 2048 | 256 |
| `vocab_size` | 32768 | 256 |
| `n_layer` | 12 | 4 |
| `window_pattern` | "SSSL" | "L" |

### 2. Batch size constants

| Constant | Original | Changed To |
|----------|----------|------------|
| `TOTAL_BATCH_SIZE` | `2**19` (~524K tokens) | `2**14` (~16K tokens) |
| `DEVICE_BATCH_SIZE` | 128 | 8 |

## Notes

- These changes trade training speed for memory — the autoregressive agent loop will still function, just with a smaller model and shorter context window.
- Some model config values (vocab_size, n_layer, window_pattern) may still be overridden at runtime by `build_model_config()` depending on tokenizer and DEPTH/WINDOW_PATTERN constants.
