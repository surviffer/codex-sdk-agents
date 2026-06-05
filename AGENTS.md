# AGENTS.md

AI agent instructions for this repository. Follow these conventions when working with this codebase.

## Project Overview

`codex-sdk-agents` is a Python project for building agents powered by the Codex SDK. It follows the `src`-layout convention with the package living under `src/codex_sdk_agents/`.

## Build, Run, Test

```bash
# Create and activate virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install in editable mode with dev dependencies
python3 -m pip install -e ".[dev]"

# Run the CLI entry point
codex-sdk-agents

# Run tests
pytest

# Run linting
ruff check src/ tests/
```

## Project Structure

```
src/codex_sdk_agents/   # Main package (src layout)
  __init__.py            # Package init, exports __version__
  main.py                # CLI entry point (main())
tests/                   # Test suite, mirrors src layout
  test_smoke.py          # Smoke tests
pyproject.toml           # Build config, dependencies, tool settings
```

## Code Conventions

- **Python version**: 3.10+
- **Linter**: Ruff, configured with line-length=88, target-version=py310
- **Package layout**: `src`-layout with `setuptools` automatic package discovery
- **Entry points**: Defined in `[project.scripts]` in `pyproject.toml`, pointing to `codex_sdk_agents.main:main`
- **Imports**: Always use the full package path (`from codex_sdk_agents.xxx import yyy`), not relative imports
- **Type hints**: Use type annotations for all public functions and methods
- **Naming**: Follow PEP 8 — `snake_case` for functions/variables, `PascalCase` for classes, `UPPER_CASE` for constants
- **Docstrings**: Use triple-double-quote docstrings for modules, classes, and public functions

## Testing

- Tests live in `tests/`, mirroring the `src/` structure
- Use `pytest` as the test runner — no custom configuration needed beyond `pyproject.toml`
- `pythonpath = ["src"]` is set in pytest config so tests can import the package directly
- Smoke tests cover basic import and version checks; add unit tests for new functionality

## Adding Dependencies

- Runtime dependencies go in `[project] dependencies`
- Dev-only dependencies (testing, linting) go in `[project.optional-dependencies] dev`
- After changing dependencies, re-run `python3 -m pip install -e ".[dev]"`

## Adding New Modules

1. Create the new `.py` file in `src/codex_sdk_agents/`
2. If it's a public submodule, re-export key symbols from `__init__.py`
3. Add corresponding tests in `tests/` with the same relative path (e.g., `src/codex_sdk_agents/foo.py` → `tests/test_foo.py`)
4. If adding a new CLI subcommand, wire it from `main.py`

## Adding New CLI Entry Points

- Add the entry point function in the package (e.g., in `main.py` or a dedicated module)
- Register it in `pyproject.toml` under `[project.scripts]`
- Keep `main.py` as the primary entry point; delegate to submodules for complex CLI logic
