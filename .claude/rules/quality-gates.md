---
paths:
  - "draft/**/*.tex"
  - "maincode/**/*.py"
---

# Quality Gates & Scoring Rubrics

## Thresholds

- **80/100 = Commit** -- good enough to save
- **90/100 = PR** -- ready for review
- **95/100 = Excellence** -- aspirational

## LaTeX Paper Sections (.tex)

| Severity | Issue | Deduction |
|----------|-------|-----------|
| Critical | Compilation failure | -100 |
| Critical | Undefined citation | -15 |
| Critical | Wrong equation / formula error | -15 |
| Critical | Overfull hbox > 10pt | -10 |
| Major | Inconsistent notation across sections | -5 |
| Major | Claim without citation | -5 |
| Major | LLM writing patterns detected | -3 |
| Minor | Style inconsistency | -1 |
| Minor | Passive voice overuse | -1 |

## Python Scripts (.py)

| Severity | Issue | Deduction |
|----------|-------|-----------|
| Critical | Syntax errors or import failures | -100 |
| Critical | Wrong specification (doesn't match paper description) | -30 |
| Critical | Hardcoded absolute paths (should use `os.path.join()`) | -20 |
| Critical | Missing canonical material ID check | -15 |
| Major | Missing random seed for stochastic code | -10 |
| Major | Missing output file generation or saving | -5 |
| Major | Inconsistent threshold usage (hardcoded instead of from `pu_metrics`) | -10 |
| Minor | Style inconsistencies or missing docstrings | -1 |

## Enforcement

- **Score < 80:** Block commit. List blocking issues.
- **Score < 90:** Allow commit, warn. List recommendations.
- User can override with justification.
