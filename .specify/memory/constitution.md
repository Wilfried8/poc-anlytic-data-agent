<!--
Sync Impact Report
Version: 0.0.0 → 1.0.0
Modified Principles:
- PRINCIPLE_1_NAME → Modular Python Source Layout
- PRINCIPLE_2_NAME → Python Craft & Standards Compliance
- PRINCIPLE_3_NAME → Test-Driven Validation Discipline
- PRINCIPLE_4_NAME → Environment & Dependency Hygiene
- PRINCIPLE_5_NAME → Traceable Delivery & Communication
Added Sections:
- Project Structure & Assets
- Development Workflow & Quality Gates
Removed Sections:
- None
Templates Requiring Updates:
- .specify/templates/plan-template.md ✅
- .specify/templates/spec-template.md ✅ Verified alignment, no edits
- .specify/templates/tasks-template.md ✅
Follow-up TODOs:
- None
-->

# PoC Analytic Data Agent Constitution

## Core Principles

### Modular Python Source Layout
- Production code MUST live under `src/poc_anlytic_data_agent/`; shared utilities belong to dedicated modules rather than scripts at the repository root.
- Every production module MUST have a mirrored `tests/` module (`tests/poc_anlytic_data_agent/...`) with `test_*.py` coverage; shared fixtures belong in `tests/conftest.py`.
- Reference datasets MUST sit in `data/` with a README capturing provenance, refresh cadence, and transformation steps; exploratory notebooks MUST remain in `notebooks/` and stay out of the runtime path.
Rationale: This structure keeps imports deterministic, simplifies packaging, and prevents experimental assets from leaking into the production runtime.

### Python Craft & Standards Compliance
- Code MUST follow PEP 8 (4-space indentation, descriptive snake_case) and include type hints plus docstrings where behavior is not obvious.
- Formatting MUST be enforced with `black` (line length 88) and linted with `ruff`; commits MUST run `pre-commit` hooks clean before merge.
- Modules MUST remain focused on a single responsibility and expose clean interfaces to support reuse.
Rationale: Consistent, modular Python keeps the codebase maintainable and meets the “clean and modular” bar expected for this project.

### Test-Driven Validation Discipline
- Features MUST begin with `pytest` tests describing expected behavior, including a smoke test for `python main.py`.
- Each change MUST keep or raise coverage to at least 85% on touched modules (`pytest --cov=poc_anlytic_data_agent` recommended before merge).
- Data-processing flows SHOULD use property-based or table-driven tests when deterministic fixtures are insufficient to cover edge cases.
Rationale: Proactive testing protects data handling correctness and stops regressions before they reach users.

### Environment & Dependency Hygiene
- Development MUST target Python 3.11 using a local virtual environment (`python -m venv .venv`; activate via `source .venv/bin/activate`).
- Dependencies MUST be installed with `pip install -e .[dev]` and tracked in `pyproject.toml`; avoid unvetted global installs.
- Tooling such as `black`, `ruff`, and `pre-commit` MUST be configured in `pyproject.toml` to keep local and CI behavior consistent.
Rationale: A disciplined environment prevents drift and keeps builds reproducible across contributors.

### Traceable Delivery & Communication
- Commits MUST follow Conventional Commits and limit scope to a single logical change, adding body context when intent is not obvious.
- Pull requests MUST document user impact, notable design choices, and instructions to run `python main.py` plus `pytest`.
- Planning artifacts (plan/spec/tasks) MUST stay synchronized with delivered code, and new datasets or notebooks MUST be linked from documentation updates.
Rationale: Transparent change management keeps collaborators aligned and accelerates review cycles.

## Project Structure & Assets

- Maintain `src/poc_anlytic_data_agent/` as the runtime package root and keep `main.py` focused on CLI orchestration.
- Mirror runtime modules inside `tests/` (for example, `tests/poc_anlytic_data_agent/services/test_agent.py`) and centralize fixtures in `tests/conftest.py`.
- Store reference datasets under `data/` with README entries citing source, refresh cadence, and transformation steps.
- House exploratory notebooks in `notebooks/` and extract durable learnings into modules or docs before release.

## Development Workflow & Quality Gates

- Bootstrap by creating `.venv` via `python -m venv .venv`, activating it, and installing dependencies with `pip install -e .[dev]`.
- Use `python main.py` for local smoke validation and keep the CLI operational during reviews.
- Run `pytest -q` for fast feedback and `pytest --cov=poc_anlytic_data_agent` before merge to verify coverage expectations.
- Execute `pre-commit run --all-files` prior to submission to enforce formatting, linting, and other hooks.
- Document non-obvious business rules in module docstrings or README updates alongside code changes.

## Governance

- Amendments require a documented rationale, refreshed Sync Impact Report, and confirmation that templates and runtime docs reflect new mandates.
- Constitution changes follow Semantic Versioning: MAJOR for principle redefinitions/removals, MINOR for added principles/sections, PATCH for clarifications.
- Maintainers MUST review compliance at least once per quarter (or each release) by sampling active modules and verifying structure, testing, and workflow adherence.
- Non-compliance discovered in review MUST result in a remediation issue referencing the violated principle and a committed resolution timeline.

**Version**: 1.0.0 | **Ratified**: 2025-10-25 | **Last Amended**: 2025-10-25
