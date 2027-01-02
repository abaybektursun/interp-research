# Exp 20F — SOTA Head-to-Head & Confound-Closure Kill-Tests (Stages A–E)
- Models: `['llama32_3b_inst']` | Stages: `['A']` | Dry: `False`
- Disjoint Haystack: `True` (`wt2_texts[240:]`, zero overlap with `wt2_texts[:240]`)
- SLEB Config: `n_chunks=128`, `seq_len=2048`, `batch_size=2` (`WT2-train`)
- Healing Config: `heal_mix=wt2`, `steps=200`

## Model: `llama32_3b_inst` (`L=28`, `k_15=4`, `k_25=7`)
| Stage | Method | Prune | MeanDepth | MidCore | GSM8K | ARC | PK-2K | MK-3K | Down4 | WT2-PPL | Token-KLD | M-CHI-det | Sel (s) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `A` | `sleb_full_train` | `15%` | `0.648` | ` 0.0%` | ` 14.8%` | ` 60.2%` | `100.0%` | ` 81.2%` | ` 64.1%` | ` 20.37` | `0.5080` | ` 62.2` | `12442.2` |
| `A` | `sleb_full_train` | `25%` | `0.603` | ` 0.0%` | `  2.3%` | ` 39.1%` | `100.0%` | ` 62.5%` | ` 51.0%` | ` 40.55` | `1.2142` | ` 51.8` | `12442.2` |

### 25%-Pruned LoRA Healed (Before → After, `disjoint_haystack=True`)
| Stage | Method | MeanDepth | Before→After Down4 | ΔDown4 | Before→After GSM8K | Before→After PPL | Drift |
|---|---|---:|---|---:|---|---|---:|
| `A` | `sleb_full_train` | `0.603` | `51.0%→49.2%` | ` -1.8pp` | ` 2.3%→ 3.9%` | ` 40.5→ 17.5` | `0.0e+00` |

