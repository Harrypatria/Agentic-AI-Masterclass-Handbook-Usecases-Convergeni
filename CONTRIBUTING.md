# Contributing to Masterclass Convergence Cookbook

Thank you for your interest in contributing! This repository follows a structured methodology to maintain quality across all five pillars.

## Before You Start

1. **Read the README** — understand the five-pillar architecture and bilingual standards.
2. **Open an issue first** for any public-surface changes (new notebooks, structural changes, curriculum modifications).

## Pull Request Types

### 1. Notebook Contributions

- Every `.ipynb` must be valid `nbformat` 4 JSON.
- Include a Colab badge in the first markdown cell pointing to the correct path.
- Include bilingual support (EN + collapsible ID blocks).
- Start with a self-contained setup cell that creates its own SQLite database.
- All code must be executable on Google Colab with zero external dependencies beyond `requirements.txt`.

### 2. Documentation & README

- Keep the bilingual toggle and Mermaid diagrams in sync.
- Update curriculum tables in both English and Bahasa Indonesia sections.
- No images committed to the repo — use Mermaid.js for diagrams.

### 3. Bug Fixes & Improvements

- Fix the specific issue without unrelated reformatting.
- If a notebook has broken JSON, fix the JSON — don't rewrite the notebook.
- Include the error and fix in your PR description.

### 4. New Pillar Content

- Follow the existing folder structure: `0X_pillar_name/`.
- Number notebooks sequentially: `01_topic.ipynb`, `02_topic.ipynb`.
- Use the same SQLite schemas (Customer/Retail Operations and Healthcare Analytics) where possible.

## PR Checklist

- [ ] One-line summary describing the change
- [ ] All `.ipynb` files are valid JSON (`python -c "import json; json.load(open('file.ipynb'))"`)
- [ ] Colab badges point to correct file paths
- [ ] No third-party author names or PII included
- [ ] No unrelated reformatting or changes
- [ ] `requirements.txt` updated if new dependencies are needed

## Code Style

- Python: follow PEP 8
- SQL: uppercase keywords (`SELECT`, `FROM`, `WHERE`)
- Markdown: ATX headings (`#`, `##`, `###`)

## Security Issues

Please report security vulnerabilities through **SECURITY.md**, not public issues.

## Questions?

Open a Discussion or reach out via the issue tracker.
