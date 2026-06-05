---
paths:
  - "draft/**/*.tex"
  - "maincode/**/*.py"
---

# Project Knowledge Base: Anomalous Hall Effect Discovery via Positive-Unlabeled Learning

**Context:** Materials science ML pipeline for discovering AHE-exhibiting materials using PU bagging across classical and graph neural network models.

---

## Key Variables

| Variable | Symbol / Code Name | Description | Source |
|----------|----------|-------------|--------|
| Material ID | `material_id` | Unique identifier from Materials Project | `combined_data_ahe.csv` |
| Anomalous Hall Effect Label | `ahe` | Binary: 1 = known positive, 0 = unlabeled (not known negative) | `combined_data_ahe.csv` |
| Material Formula | `formula_pretty` | Pretty-printed chemical formula | `combined_data_ahe.csv` |
| Predicted Score | $\hat{s}$ / `score` | Model probability (out-of-bag, min-max normalized to [0,1]) | Pipeline outputs |
| Predicted Label | $\hat{y}$ / `pred_label` | Binary classification at threshold τ = 0.7 | Pipeline outputs |
| Classification Threshold | $\tau$ | Score cutoff (fixed at 0.7 across all models) | `maincode/common/pu_metrics.py` |

## Notation Registry

| Symbol | Meaning | Section Introduced | Anti-Pattern |
|--------|---------|-------------------|-------------|
| $\hat{s}$ | Predicted score (probability) from model | Methods | Don't use $p$ or $P$ (can confuse with positive class) |
| $\hat{y}$ | Predicted label (0 or 1) | Methods | |
| $\tau$ | Classification threshold | Methods | Don't hardcode; always reference `THRESHOLD = 0.7` |
| Recall@τ | Fraction of known positives scoring ≥ τ | Results | Headline metric; only metric reported on this task |
| $\mathcal{P}$ | Set of known positive materials | Methods | Known positives; fixed set size ~4,734 |
| $\mathcal{U}$ | Set of unlabeled materials | Methods | Unlabeled pool; ~18,141 materials |

## Key Papers

| Paper | Citation Key | Role in Paper |
|-------|-------------|--------------|
| [To be filled in during writing] | `authorYYYYkeyword` | Foundational / methodological precedent / application domain |

---

## Data Summary

- **Dataset:** Materials Project AHE discovery
- **Pool structure:** 22,873 materials total
  - Known positives ($\mathcal{P}$): ~4,734 materials with `ahe=1`
  - Unlabeled ($\mathcal{U}$): ~18,141 materials with `ahe=0` (not known negatives; missing label)
- **Key data files:**
  - `combined_data_ahe.csv` — tabular features + material IDs
  - `maincode/rescgnn_pu/cif_data/` — CIF crystal structure files
  - `heldoutdata/weyl_cif_data/` — Weyl semimetals (held-out evaluation set)
- **Notable choices:**
  - Rows missing `formula_pretty` dropped (n=2); canonical pool = 22,873
  - True negatives don't exist (negative class unreliable); PU bagging used instead
  - Leave-out positives: 5% of $\mathcal{P}$ (~237 materials) never seen during training
  - Weyl semimetals used as structurally distinct positive hold-out test

## Known Methodological Decisions

| Decision | Rationale | Section |
|----------|-----------|---------|
| Positive-Unlabeled Learning (not standard supervised) | True negatives don't exist; materials with `ahe=0` are unlabeled, not confirmed negative | Methods / Background |
| Threshold τ = 0.7 (fixed) | Balances recall and false positive rate; determined empirically | Methods |
| Recall as sole headline metric | Negative class unreliable; AUC/F1/accuracy omitted per Wang et al. 2025 | Results |
| Leave-out 5% of positives | Enables out-of-bag and hold-out evaluation without data leakage | Evaluation |
| Score normalization: min-max on unlabeled pool range | Ensures consistent interpretation across pipelines; unlabeled min/max saved in `.npy` | Methods |
| Transfer learning (ResCGCNN + Hybrid) | Pre-trained backbone from spin Hall conductivity task; frozen except final layers | Methods |
| 30 bags per model | Empirically chosen for stability; each bag uses 10% positive-only test split | Methods |

## Anti-Patterns (Don't Do This)

| Anti-Pattern | What Happened | Correction |
|-------------|---------------|-----------|
| Hard-coded threshold (e.g., 0.5 or 0.8) | Inconsistency across paper and code | Always import `THRESHOLD` from `pu_metrics` |
| Reporting F1 or accuracy on this task | Misleading on unreliable negative class | Report recall only; explain why in methods |
| Using different leave-out positive sets | Data leakage across pipeline comparisons | All pipelines read same `maincode/leaveout_pos.csv` |
| CIF data mutation during concurrent inference | Race conditions, corrupted results | Sequential execution of GNN scripts (documented in CLAUDE.md) |
| Forgetting score normalization | Scores not comparable across train/test | Always normalize using saved `unlab_score_range.npy` |

## Code Pitfalls

| Bug / Issue | Impact | Fix |
|-------------|--------|-----|
| `id_prop.csv` mutated in place by GNN scripts | Subsequent bags see stale IDs | Run GNN scripts sequentially; never concurrently |
| Missing PyTorch device fallback on Mac | MPS OOM/hang | Set `PYTORCH_ENABLE_MPS_FALLBACK=1` before torch import |
| Forgetting to drop rows with NaN `formula_pretty` | Inconsistent pool size across pipelines | Use `canonical_material_ids()` from `pu_metrics` |
| Mixing seed + stochastic ops across bags | Non-reproducible per-bag results | Set seed once at script top; verify bagging loop is stateless |

---

## Quick Reference: File Locations

| What | Where | Notes |
|------|-------|-------|
| Canonical material IDs + threshold + metrics functions | `maincode/common/pu_metrics.py` | Single source of truth |
| Leave-out positive set | `maincode/leaveout_pos.csv` | Generated once; read by all pipelines |
| Classical PU outputs | `maincode/classical_pu/outputs/` | Metrics, predictions, feature importance |
| GNN data + training outputs | `maincode/rescgnn_pu/pu_results/` | Checkpoints, per-bag metrics |
| Hybrid model outputs | `maincode/hybrid_pu/` | No separate outputs folder; check `pu_results/` if it exists |
| Aggregate plots | `maincode/plots/` | t-SNE, loss curves, distribution plots |
| Held-out evaluation (Weyl) | `heldoutdata/weyl_cif_data/` | Structurally distinct positive set for validation |
