# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Web search skill
Always use web-search skill for any web search.

## Environment Setup & Python Management

This project uses `uv` for all Python dependency and environment management.

- **Python version:** 3.12
- **Virtual environment:** `.venv/`

### Common uv Commands

| Task | Command |
|------|---------|
| Run a Python script | `uv run python script.py` |
| Run a module | `uv run python -m module_name` |
| Add a dependency | `uv add package_name` |
| Add a dev dependency | `uv add --dev package_name` |
| Remove a dependency | `uv remove package_name` |
| Sync environment | `uv sync` |
| Update all dependencies | `uv lock --upgrade && uv sync` |

### Guidelines

- **Always use `uv run`** to execute Python scripts—this ensures the correct virtual environment and dependencies are used without manual activation.
- **Never use `pip install`** directly; use `uv add` to add packages so they are tracked in `pyproject.toml`.
- After cloning or pulling changes, run `uv sync` to ensure your environment matches the lockfile.
