# Task: Build a Python URL Shortener CLI + API

## Goal
Build a fully tested Python package that provides both a FastAPI REST API and a
Typer CLI for shortening URLs, storing them in SQLite, and resolving them back.

---

## Requirements

### Core functionality
- Shorten a long URL to a random 6-character slug (e.g. `abc123`)
- Resolve a slug back to the original URL
- Store all entries in a local SQLite database (`urls.db`)
- Track hit count each time a slug is resolved
- Delete a slug

### API (`src/urlshortener/api.py`)
- `POST /shorten` — body: `{"url": "https://..."}` → returns `{"slug": "abc123", "short_url": "http://localhost:8000/abc123"}`
- `GET /{slug}` — redirects to original URL (HTTP 307), increments hit count
- `DELETE /{slug}` — deletes the entry
- `GET /stats/{slug}` — returns `{"slug": "...", "url": "...", "hits": N, "created_at": "..."}`

### CLI (`src/urlshortener/cli.py`)
- `urlshort shorten <url>` — prints the short URL
- `urlshort resolve <slug>` — prints the original URL
- `urlshort stats <slug>` — prints hit count and creation date
- `urlshort delete <slug>` — removes the entry
- `urlshort --version` — prints current version

### Data model (`src/urlshortener/models.py`)
```python
@dataclass
class ShortURL:
    slug: str
    original_url: str
    hits: int
    created_at: datetime
```

---

## Tech Stack
- Python 3.11+
- FastAPI + uvicorn
- SQLAlchemy 2.x (sync, SQLite)
- Typer for CLI
- pytest + httpx (for API tests)
- ruff (linting + formatting)
- mypy (type checking)
- pyproject.toml with `[project.scripts]` entry point

---

## Project Structure to Create
```
src/
  urlshortener/
    __init__.py        # version = "0.1.0"
    models.py          # ShortURL dataclass + SQLAlchemy table
    database.py        # engine, session, init_db()
    service.py         # create_short_url(), resolve(), delete(), get_stats()
    api.py             # FastAPI app
    cli.py             # Typer app
tests/
  conftest.py          # shared fixtures (test DB, test client)
  test_models.py
  test_service.py
  test_api.py
  test_cli.py
pyproject.toml
README.md
```

---

## Done When
- [ ] `pip install -e .` exits 0
- [ ] `urlshort --help` works and shows all commands
- [ ] `uvicorn urlshortener.api:app` starts without errors
- [ ] `pytest tests/ -v` exits 0 (all tests pass)
- [ ] `pytest tests/ --cov=src --cov-fail-under=85` exits 0
- [ ] `mypy src/ --ignore-missing-imports` exits 0
- [ ] `ruff check .` exits 0
- [ ] `ruff format --check .` exits 0
- [ ] `README.md` contains install steps and a usage example for both CLI and API

---

## Constraints
- Do NOT use async SQLAlchemy — sync only for simplicity
- Do NOT hardcode any ports or file paths — use config or defaults
- Slugs must be URL-safe (alphanumeric only)
- Duplicate URLs should return the existing slug, not create a new one
- All functions must have type hints and docstrings
- Tests must use a temporary in-memory SQLite DB (not `urls.db`)

---

## Verification Script
Create `verify.sh` and make sure it exits 0:

```bash
#!/bin/bash
set -e
echo "==> Installing..."
pip install -e . -q

echo "==> Running tests..."
pytest tests/ --cov=src --cov-fail-under=85 -q

echo "==> Type checking..."
mypy src/ --ignore-missing-imports -q

echo "==> Linting..."
ruff check . -q
ruff format --check . -q

echo "✅ All checks passed"
```
