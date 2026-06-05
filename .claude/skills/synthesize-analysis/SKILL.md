---
name: synthesize-analysis
description: Generate new plots, metrics, or tables from existing pipeline outputs without re-training. Query outputs, write Python to synthesize analysis, save to draft/figures/ or draft/tables/.
argument-hint: "[query describing desired analysis or visualization]"
---

# Synthesize Analysis from Existing Outputs

Generate new plots, metrics, or tables from saved pipeline outputs without re-running experiments.

**Input:** `$ARGUMENTS` -- a natural language description of what you want to analyze, plot, or compare.

## Examples

- `/synthesize-analysis plot recall vs threshold for all three models`
- `/synthesize-analysis create a confusion matrix for the hybrid model on Weyl semimetals`
- `/synthesize-analysis generate a comparison table of feature importance across classical models`
- `/synthesize-analysis show t-SNE embedding colored by predicted label (hybrid model)`
- `/synthesize-analysis plot model scores distribution for materials scoring > 0.7`

## Steps

1. **Parse the query** from `$ARGUMENTS` — identify:
   - Which model(s) (classical: LR/SVM/RF/XGBoost; GNN: ResCGCNN; Hybrid: fusion model)?
   - What metric or visualization (recall, scores, confusion matrix, importance, embedding, distribution)?
   - Which data or subset (all materials, Weyl hold-out, leave-out positives, high-confidence predictions)?

2. **Locate output files** by reading `CLAUDE.md` Architecture section:
   - Classical PU outputs: `maincode/classical_pu/outputs/` → `metrics.csv`, `*_predictions.pkl`, feature importance
   - ResCGCNN PU outputs: `maincode/rescgnn_pu/pu_results/` → best checkpoints, per-bag metrics
   - Hybrid PU outputs: check `maincode/hybrid_pu/` or `maincode/hybrid_pu/pu_results/` if it exists
   - Aggregate plots: `maincode/plots/`
   - Weyl evaluation: `heldoutdata/weyl_cif_data/`

3. **Load and inspect the data:**
   - Read CSVs with `pd.read_csv()`
   - Load pickle objects with `pickle.load()`
   - Load numpy arrays with `np.load()`
   - Check shapes, columns, and data types

4. **Write Python to synthesize:**
   - Filter/aggregate data as needed
   - Generate the plot, table, or metric
   - Use consistent color palettes and styling across plots
   - Save figures to `draft/figures/` with descriptive names (PDF preferred for LaTeX)
   - Save tables to `draft/tables/` as LaTeX or CSV

5. **Report what was created:**
   - File path (e.g., `draft/figures/hybrid_recall_threshold.pdf`)
   - LaTeX reference (e.g., `\includegraphics{figures/hybrid_recall_threshold.pdf}`)
   - Brief description of what the analysis shows

## Important

- **Do NOT re-train models.** This skill synthesizes from saved outputs only.
- **Reproduce the scoring scheme:** Use min-max normalization with the saved `unlab_score_range.npy` if it exists.
- **Respect threshold τ = 0.7:** Use this threshold consistently (import from `pu_metrics.THRESHOLD` if possible).
- **Material ID consistency:** Use `canonical_material_ids()` from `maincode/common/pu_metrics.py` to ensure consistency.
- **Seed reproducibility:** If generating randomized plots (e.g., t-SNE), set the random seed at the top of the script.
- **Document the script:** Add comments explaining the data source, filtering, and any transformations applied.

## Output Locations

| Type | Location | Naming Convention |
|------|----------|------------------|
| Figures (plots) | `draft/figures/` | `{model}_{metric}_{descriptor}.pdf` (e.g., `hybrid_recall_threshold.pdf`) |
| Tables (LaTeX) | `draft/tables/` | `{model}_{metric}.tex` (e.g., `classical_importance_comparison.tex`) |
| Tables (data) | `draft/tables/` | `{model}_{metric}.csv` (e.g., `all_models_metrics_summary.csv`) |

After creating a file, provide the LaTeX reference so you can add it directly to your `.tex` files:
- **For figures:** `\includegraphics[width=0.8\textwidth]{figures/filename.pdf}`
- **For tables (LaTeX):** `\input{tables/filename.tex}`
- **For tables (CSV):** Include the CSV data in a LaTeX `table` environment in your `.tex` file

## Script Template

```python
import os
import pandas as pd
import numpy as np
import pickle
import matplotlib.pyplot as plt
from matplotlib import rcParams

# Set seed for reproducibility
np.random.seed(42)

# Load outputs
metrics = pd.read_csv("maincode/classical_pu/outputs/metrics.csv")
# ... more loading ...

# Process and analyze
# ... your analysis here ...

# Save figure
plt.savefig("draft/figures/analysis_name.pdf", dpi=300, bbox_inches='tight')
plt.close()

print("✓ Saved: draft/figures/analysis_name.pdf")
```

## When to Use This

- You want a new visualization not yet in `draft/figures/`
- You need a comparison table summarizing results across models
- You want to slice the data differently (e.g., filter by material type, score range)
- You need to combine outputs from multiple pipelines for comparison
- You're validating results or exploring hypotheses
