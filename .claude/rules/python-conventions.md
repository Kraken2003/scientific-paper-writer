---
paths:
  - "maincode/**/*.py"
---

# Python Code Standards

**Standard:** Senior research engineer + ML practitioner quality  
**Context:** Materials science ML pipelines; analysis/synthesis scripts only (model training in `maincode/*/` follows separate standards)

---

## 1. Reproducibility

- Random seeds set once at module/script top (e.g., `np.random.seed(42)`, `torch.manual_seed(42)`)
- Imports grouped: stdlib → third-party → local (PEP 8)
- All paths relative to repository root; use `os.path.join()` or `pathlib.Path`
- Output directories created safely: `os.makedirs(..., exist_ok=True)`
- No hardcoded data paths; reference `CLAUDE.md` documented locations

## 2. Function Design

- `snake_case` naming; verb-noun pattern (e.g., `plot_recall_threshold`, `load_model_outputs`)
- Docstrings for non-trivial functions (one-liner OK for obvious helpers)
- Type hints encouraged where they clarify intent
- Default parameters; no magic numbers (use constants with names)
- Return meaningful objects (dataframes, dicts, or custom objects)

## 3. Domain Correctness

- Material IDs and formula names must match canonical set from `maincode/common/pu_metrics.py` (cross-check via `canonical_material_ids()`)
- Threshold values (e.g., 0.7) sourced from `pu_metrics.THRESHOLD`, not hard-coded
- Score normalization: use the unlabeled min/max from `pu_metrics` (saved as `.npy`)
- Recall is the headline metric; never report accuracy/F1/AUC on this task (negative class unreliable per Wang et al. 2025)

## 4. Figure/Plot Standards

```python
import matplotlib.pyplot as plt
# Save to draft/figures/ or maincode/plots/ as appropriate
plt.savefig("draft/figures/figure_name.pdf", dpi=300, bbox_inches='tight')
plt.close()
```

- Consistent color palette across all plots
- Axis labels in sentence case with units (e.g., "Recall @ threshold = 0.7")
- Legend placed to avoid obscuring data
- PDF format preferred for LaTeX inclusion
- Figures must be reproducible: include seeds, document all data sources

## 5. Common Pitfalls

| Pitfall | Impact | Prevention |
|---------|--------|------------|
| Hardcoded file paths | Breaks on other machines | Use `os.path.join()` with paths relative to repo root |
| Forgetting to set seed | Non-reproducible results | Set all seeds at script top |
| Inconsistent material ID handling | Silent mismatches between pipelines | Use `canonical_material_ids()` from `pu_metrics` |
| Saving plots without closing | Memory leaks in loops | Always `plt.close()` after `savefig()` |
| Mixing train/test splits | Evaluation corruption | Document train/test logic explicitly |

## 6. Line Length

**Standard:** Keep lines <= 100 characters.

**Exception:** Long pandas/numpy operations may exceed 100 chars if breaking harms readability. Use comments to explain the operation.

## 7. Code Quality Checklist

```
[ ] Imports organized (stdlib → third-party → local)
[ ] All random seeds set once at top
[ ] All paths relative to repo root
[ ] Functions documented (docstring or clear from name)
[ ] Plots use consistent theme + explicit dpi/dimensions
[ ] Material IDs sourced from canonical set or cross-checked
[ ] Threshold values sourced from pu_metrics, not hard-coded
[ ] Comments explain WHY not WHAT
[ ] No hardcoded data paths (reference CLAUDE.md)
```
