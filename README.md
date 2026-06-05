# Claude Skill Repository

This repository contains a set of Claude skill definitions and workspace rules for an academic writing and research support workflow.

## Contents

- `.claude/skills/` — individual Claude skills, each defined in its own folder with a `SKILL.md` manifest.
- `.claude/rules/` — project-specific instruction files and workflow rules that govern how the skills should behave in this workspace.
- `.claude/settings.local.json` — local workspace settings for the Claude skill environment.

## Included Skills

- `ai-humanizer` — cleans AI-style writing and rewrites text to sound natural and human.
- `commit` — stages and commits repository changes with recommended grouping and messages.
- `compile-latex` — compiles LaTeX papers using `latexmk` and checks for common issues.
- `lit-review` — performs structured literature review synthesis and citation extraction.
- `scientific-paper-writer` — drafts computational materials science research paper content with the expected venue conventions.
- `synthesize-analysis` — generates analysis outputs such as plots, tables, or summary metrics from existing pipeline data.

## Usage

This repository is intended to be used as a Claude skill workspace rather than a conventional code library.

1. Open the workspace in Claude or compatible environment.
2. Invoke the relevant skill by name when you need to draft, edit, review, or analyze academic writing.
3. Update or extend skills by editing the corresponding `.claude/skills/<skill-name>/SKILL.md` file.

## Development Notes

- Add new skills by creating a new folder under `.claude/skills/` and placing a `SKILL.md` file inside it.
- Keep skill metadata and usage guidance inside each skill manifest.
- `.claude/rules/` can be used to define workspace-level behaviors, instructions, and project conventions.

## Notes

- This repository is not a standard application package. Its primary purpose is to host Claude skill definitions and workspace guidance.
- For any changes to skill behavior, edit the skill manifest files directly.
