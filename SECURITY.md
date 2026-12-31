# Security Policy

## Supported Versions

| Version | Supported |
|---------|-----------|
| `main`  | Yes       |
| Other branches | No |

Only the `main` branch receives security fixes.

## Threat Model

This repository contains **educational Jupyter notebooks** and **SQLite databases created at runtime**. The primary attack surfaces are:

1. **Notebook code execution** — All notebooks are designed to run in Google Colab's sandboxed environment. They create in-memory or local SQLite databases with synthetic data only.
2. **Dependency supply chain** — Packages listed in `requirements.txt` are pinned to minimum versions. Review `requirements.txt` before installing.
3. **Colab badge URLs** — Badge links point to this repository's GitHub path. Verify URLs match `github.com/Harrypatria/SQLite_Advanced_Tutorial_Google_Colab`.

## Reporting a Vulnerability

**Do not open a public issue for security vulnerabilities.**

Report by email to **hpatria85@gmail.com** with:

- The affected file(s) and line number(s)
- Steps to reproduce
- The commit SHA you tested against
- Impact assessment

### Response Timeline

| Milestone | Target |
|-----------|--------|
| Acknowledgement | Within 72 hours |
| Triage & severity assessment | Day 7 |
| Fix & advisory | Day 30 |

## Out of Scope

The following are **not** considered vulnerabilities in this repository:

- **Synthetic SQLite databases** — All data is generated at runtime from random seeds. No real PII is stored.
- **Notebook outputs** — Rendered outputs in `.ipynb` files are for display only and contain no secrets.
- **Third-party package vulnerabilities** — Report these to the upstream package maintainer, not here.
- **Google Colab environment issues** — These are Google's responsibility.

## Hardening for Production Use

If you adapt any notebook code for production:

- Replace SQLite with a production database (PostgreSQL, etc.)
- Add proper authentication and authorization
- Sanitize all user inputs before SQL execution
- Never use `f-string` or `.format()` for SQL query construction — use parameterized queries
- Review and pin all dependency versions
- Enable logging and monitoring
