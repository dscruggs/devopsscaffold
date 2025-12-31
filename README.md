# Python Project Scaffold

A minimal Python project template including code structure, tests, task runner with makefile, pre-commit hooks, and github CI. The goal is to be able to clone this and run with it on a new project.

## Layout

```
.
├── .github/workflows/ci.yml
├── .pre-commit-config.yaml
├── Makefile
├── pyproject.toml
├── src/
│   └── hello_world.py
└── tests/
    └── test_hello_world.py
```

## Stack

- [UV](https://docs.astral.sh/uv/) - Python and dependency management
- [Ruff](https://docs.astral.sh/ruff/) - Linting and formatting
- [ty](https://docs.astral.sh/ty/) - Type checking
- [pytest](https://docs.pytest.org/) - Testing

## Use this for a new project

```bash
git clone <this-repo> <your-project>
cd <your-project>
rm -rf .git
git init
```

- Update `pyproject.toml` `[project].name` (and any other metadata you want).
- Replace the code in `src/` and `tests/`.

## Quick start

`uv` is the only prerequisite.

```bash

# Install dependencies
uv sync

# Run tests
uv run pytest

# Optional: install pre-commit hooks (one-time)
uv run pre-commit install

# Run all checks
make check
```

## Development

```bash
make install     # Sync dependencies
make lint        # Check code quality
make format      # Auto-format code
make typecheck   # Run type checker
make test        # Run tests
make check       # Run all checks
make clean       # Clean up caches
```

## Pre-commit Hooks

```bash
# Install hooks (one-time setup)
uv run pre-commit install

# Hooks run automatically on commit
git commit -m "Your message"
```
