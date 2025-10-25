# Repository Guidelines

## Project Structure & Module Organization
The repository currently contains the entry script `main.py`, metadata in `pyproject.toml`, and an empty `README.md`. Add all production modules under `src/poc_anlytic_data_agent/` to keep imports clean, and reserve the root for tooling. Mirror that layout in `tests/` so every module has a matching `test_*.py`. Store reference datasets in `data/` with a short README describing provenance, and keep experimental notebooks in `notebooks/` to separate exploratory work from the runtime code.

## Build, Test, and Development Commands
Use Python 3.11. Create an isolated environment with `python -m venv .venv` and activate it via `source .venv/bin/activate`. Install dependencies locally with `pip install -e .[dev]` once a `[project.optional-dependencies.dev]` section is added. Run the application entry point during development with `python main.py`. Execute the test suite using `pytest`, and prefer `pytest -q` for fast feedback. Add `pre-commit run --all-files` after configuring hooks to keep formatting consistent.

## Coding Style & Naming Conventions
Follow PEP 8 with 4-space indentation and descriptive snake_case names for functions, files, and directories. Classes should use CapWords, and constants remain upper snake case. Format code with `black` (line length 88) and lint with `ruff`; configure both in `pyproject.toml` so CI matches local expectations. Keep modules focused on a single responsibility and document non-obvious logic with concise docstrings.

## Testing Guidelines
Write tests with `pytest` and group fixtures in `tests/conftest.py`. Name tests after the behavior under scrutiny, e.g., `test_agent_handles_empty_payload`. Aim for at least 85% coverage on new logic; use `pytest --cov=poc_anlytic_data_agent` once coverage tools are configured. Prefer property-based or table-driven tests for data-processing flows and include smoke tests for the CLI entry point.

## Commit & Pull Request Guidelines
Craft commit messages using Conventional Commits (`feat:`, `fix:`, `chore:`) to keep the history scannable. Limit commits to a single logical change and include context in the body when the intent is not obvious. Pull requests should describe the user impact, list notable design choices, and link related issues. Add screenshots or sample outputs when behavior changes. Ensure CI passes and reviewers can run `python main.py` and `pytest` without additional setup.
