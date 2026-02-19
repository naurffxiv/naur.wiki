# Migration Guide: Moving to uv

This guide explains how to migrate your local development environment for `moddingway` from the legacy `pip`+`requirements.txt` workflow to the new `uv`+`pyproject.toml` workflow.

## What Changed and Why?

We have migrated from `pip` and manual virtual environment management to `uv`.

**Key Benefits:**

- **Speed**: `uv` is significantly faster at resolving and installing dependencies.
- **Determinism**: The `uv.lock` file ensures every developer has the exact same environment.
- **Python Version Management**: `uv` automatically downloads and manages the required Python version (3.14 for this project), as declared in `pyproject.toml`.
- **Simplicity**: No manual `venv` activation needed -- `uv run` and `make` targets handle it.

## How to Migrate Your Local Environment

If you have an existing local setup, follow these steps to transition:

1. **Install uv**: If you haven't already, install [uv](https://docs.astral.sh/uv/getting-started/installation/).

   On Windows:

   ```bash
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```

   On Linux/macOS:

   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

   Or run `make install` from the repo root -- it will install uv automatically if missing.

2. **Clean Up Old Environment**:

   ```bash
   make clean-venv
   ```

   This removes your old `.venv` folder to avoid any conflicts.

3. **Perform New Setup**:

   From the repo root (installs all services):

   ```bash
   make install
   ```

   Or from `services/moddingway/` (moddingway only):

   ```bash
   make sync
   ```

   This will create a new `.venv` using `uv`, download Python 3.14 if necessary, and install all dependencies from `uv.lock`.

4. **Verify Setup**:

   ```bash
   uv run python --version  # Should show Python 3.14.x
   make test                # Verify tests still pass
   ```

## Common Issues and Solutions

### Dependency Mismatches

If you see errors about "stale lockfile" or "out of sync", run:

```bash
make sync
```

Or directly with uv:

```bash
uv sync --all-groups
```

This installs/updates your `.venv` to match `uv.lock` exactly. If you've changed `pyproject.toml` and need to regenerate the lockfile:

```bash
make lock
# or directly
uv lock
```

### Python Version Conflicts

If `uv` cannot find or download Python 3.14, try installing it manually:

```bash
uv python install 3.14
```

### `requirements.txt` Files Have Been Removed

The `requirements.txt` and `requirements-dev.txt` files **have been completely removed** and do not exist in the uv-based workflow. This is a clean break, not a deprecation period. All dependency management is done exclusively through `uv add`, `uv remove`, or by editing `pyproject.toml` directly.

## Summary of New Commands

| Old Command | New Command | Note |
| :--- | :--- | :--- |
| `pip install <pkg>` | `uv add <pkg>` | Updates `pyproject.toml` and `uv.lock` |
| `pip install -r requirements.txt` | `make sync` or `uv sync --all-groups` | Run from service dir; use `make install` from repo root |
| `pip install -r requirements-dev.txt` | `uv sync --all-groups` | Installs prod + dev deps |
| _(regenerate lockfile)_ | `make lock` or `uv lock` | Run after editing `pyproject.toml` |
| `source venv/bin/activate` | Not needed | Use `uv run <cmd>` or `make <cmd>` |
| `python <file>` | `uv run python <file>` | |
| `python -m pytest` | `make test` or `uv run pytest` | |
| `python -m ruff format` | `make format` or `uv run ruff format .` | |
| `python -m ruff check` | `make lint` or `uv run ruff check .` | `make lint` runs format, ruff check, and `ty check` |
| `python -m ty check` | `make ty` or `uv run ty check .` | |
