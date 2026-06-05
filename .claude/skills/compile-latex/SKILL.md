---
name: compile-latex
description: Compile the LaTeX research paper with latexmk. Use when compiling the draft after making changes.
disable-model-invocation: true
argument-hint: "[optional: specific .tex file, defaults to main.tex]"
---

# Compile LaTeX Paper

Compile the research paper using latexmk with full citation resolution.

## Steps

1. **Compile from repository root** with working directory flag:

```bash
latexmk -pdf -cd draft/main.tex 2>&1 | tail -50
```

If `$ARGUMENTS` specifies a different file:
```bash
latexmk -pdf -cd draft/$ARGUMENTS 2>&1 | tail -50
```

2. **Check for warnings and errors:**
   - Grep output for `Overfull \\hbox` warnings
   - Grep for `undefined citations`, `Label(s) may have changed`, or `File not found`
   - Check if any `\includegraphics{}` or `\input{}` references are broken
   - Report any issues found

3. **Open the PDF** for visual verification:
   ```bash
   open draft/main.pdf
   ```

4. **Report results:**
   - ✓ Compilation success/failure
   - Number of warnings (overfull hbox, undefined citations, missing files)
   - Whether referenced figures/tables exist
   - PDF page count

## Why latexmk?
latexmk automatically determines how many compilation passes are needed (including bibtex) and routes auxiliary files to `aux_files/` via `.latexmkrc`. No manual pass management.

## Important
- **Use the `-cd` flag** to ensure latexmk runs from the `draft/` directory (manages paths correctly)
- If compilation fails, check `draft/aux_files/main.log` for detailed error messages
- All figures in `draft/figures/` and tables in `draft/tables/` must exist before compilation
- If a new figure is needed, use `/synthesize-analysis` to generate it first
