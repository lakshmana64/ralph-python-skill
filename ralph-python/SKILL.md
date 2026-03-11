---
name: ralph-python
description: >
  Automate Python development tasks using Ralph Orchestrator. Use this skill whenever
  a user wants to automate Python workflows with ralph — including writing PROMPT.md files
  for Python projects, setting up pytest/linting/packaging pipelines, scaffolding Flask/FastAPI
  apps, running TDD loops, automating refactoring, or any Python dev task driven by an AI
  agent loop. Trigger on phrases like "automate my Python project with ralph", "ralph for
  Python", "write a PROMPT.md for my Flask app", "TDD with ralph", or "use ralph to build X in Python".
---

# Ralph + Python Dev Automation

Use Ralph Orchestrator to run an AI agent in a loop that builds, tests, refactors, and ships
Python projects autonomously — stopping only when the task is verifiably done.

---

## 1 · Install & Setup

```bash
# Install ralph (Python v1 — pip/uv)
git clone https://github.com/mikeyobrien/ralph-orchestrator.git
cd ralph-orchestrator
uv sync           # recommended
# or: pip install -e .

# Set your API key
export ANTHROPIC_API_KEY="sk-ant-..."

# Init in your Python project root
cd /path/to/my-python-project
ralph init
```

This creates:
- `PROMPT.md` — edit this with your task
- `ralph.yml` — config (agent, limits, etc.)
- `.agent/` — workspace (checkpoints, metrics, scratchpad)

---

## 2 · PROMPT.md Templates for Python Tasks

### New Python package / library

```markdown
# Task: Build Python package — <PACKAGE_NAME>

## Goal
Create a pip-installable Python package that <does X>.

## Requirements
- Package structure with `src/` layout
- `pyproject.toml` with metadata, dependencies, and build config
- Public API: <list functions/classes>
- Type hints throughout
- Docstrings on all public functions

## Done When
- [ ] `pip install -e .` succeeds
- [ ] `pytest tests/` exits 0 with ≥ 90% coverage
- [ ] `mypy src/` reports no errors
- [ ] `ruff check .` reports no issues

## Stack
- Python 3.11+
- pytest + pytest-cov
- mypy, ruff
```

### Flask / FastAPI web app

```markdown
# Task: Build <APP_NAME> with Flask/FastAPI

## Goal
Build a REST API that <does X>.

## Endpoints
- `GET /items` — list all items
- `POST /items` — create item
- `GET /items/{id}` — get by id
- `DELETE /items/{id}` — delete

## Requirements
- SQLite via SQLAlchemy (or specify your DB)
- Pydantic models for request/response validation
- Error handling: 404, 422, 500
- Unit tests for all endpoints using TestClient / pytest

## Done When
- [ ] `uvicorn app.main:app` starts without errors
- [ ] All endpoints return correct status codes
- [ ] `pytest tests/` exits 0
- [ ] No hardcoded secrets

## Stack
- FastAPI + uvicorn
- SQLAlchemy 2.x
- Pydantic v2
- pytest + httpx
```

### TDD — test-driven feature

```markdown
# Task: TDD implementation of <FEATURE>

## Goal
Implement <feature> using strict red-green-refactor TDD.

## Steps (in order — do not skip)
1. Write failing tests for <sub-feature A>
2. Write minimal code to make tests pass
3. Refactor — no behaviour change
4. Repeat for <sub-feature B>, <sub-feature C>

## Done When
- [ ] All tests written BEFORE implementation
- [ ] `pytest tests/ -v` exits 0
- [ ] Coverage ≥ 95% (`pytest --cov=src --cov-report=term-missing`)
- [ ] No implementation code exists without a corresponding test

## Constraints
- Use pytest only (no unittest)
- No mocking of internal functions — only external I/O
```

### Refactor existing codebase

```markdown
# Task: Refactor <MODULE> for readability and testability

## Goal
Improve code quality of `src/<module>.py` without changing public behaviour.

## Refactoring Goals
- Break functions longer than 30 lines into smaller units
- Remove all global state
- Add type hints to all functions
- Replace any `print()` calls with `logging`

## Done When
- [ ] All existing tests still pass (do not delete any tests)
- [ ] `mypy src/<module>.py` exits 0
- [ ] `ruff check src/<module>.py` exits 0
- [ ] No function exceeds 30 lines
- [ ] Git diff shows no behaviour-changing modifications

## Constraints
- Do NOT change the public API (function names, signatures)
- Do NOT add new dependencies
```

### Data pipeline / ETL script

```markdown
# Task: Build Python ETL pipeline — <PIPELINE_NAME>

## Goal
Read data from <source>, transform it, write to <destination>.

## Pipeline Steps
1. Extract: read from <CSV / API / DB>
2. Transform: <filter / aggregate / reshape>
3. Load: write to <CSV / SQLite / Parquet>

## Requirements
- Idempotent (re-running produces same output)
- Logging at each stage
- Handle missing/malformed rows gracefully

## Done When
- [ ] Script runs end-to-end: `python pipeline.py`
- [ ] Output matches expected schema
- [ ] `pytest tests/test_pipeline.py` exits 0
- [ ] Invalid rows are logged and skipped, not crashed on

## Stack
- pandas or polars
- pytest
- loguru or stdlib logging
```

### CLI tool

```markdown
# Task: Build Python CLI tool — <TOOL_NAME>

## Goal
A command-line tool that <does X>, installable via pip.

## Commands
- `<tool> run <input>` — main command
- `<tool> --version` — print version
- `<tool> --help` — auto-generated help

## Requirements
- Built with Typer or Click
- Entry point defined in pyproject.toml
- Coloured terminal output

## Done When
- [ ] `pip install -e .` and `<tool> --help` works
- [ ] All commands work as documented
- [ ] `pytest tests/` exits 0
- [ ] Works on Python 3.11+
```

---

## 3 · ralph.yml for Python Projects

```yaml
agent: claude                  # claude recommended for Python
prompt_file: PROMPT.md
max_iterations: 50
max_runtime: 7200              # 2 hours
max_cost: 10.0                 # USD hard stop
verbose: false

adapters:
  claude:
    enabled: true
    timeout: 300
```

---

## 4 · Recommended Run Commands

```bash
# Standard Python project run
ralph run -a claude

# Quick inline task (no PROMPT.md needed)
ralph run -a claude -p "Add type hints to all functions in src/utils.py and make mypy pass"

# TDD loop with tight iteration limit
ralph run -a claude --max-iterations 20 --verbose

# Dry run to validate setup first
ralph run --dry-run
```

---

## 5 · Completion Criteria Cheatsheet

Use these as `Done When` items in any PROMPT.md:

| Goal | Criterion |
|------|-----------|
| Tests pass | `pytest tests/` exits 0 |
| High coverage | `pytest --cov=src --cov-fail-under=90` exits 0 |
| Type-safe | `mypy src/` exits 0 |
| Linted | `ruff check .` exits 0 |
| Formatted | `ruff format --check .` exits 0 |
| Installable | `pip install -e .` exits 0 |
| No secrets | No hardcoded API keys or passwords |
| Docs exist | All public functions have docstrings |

---

## 6 · Monitoring & Recovery

```bash
# Check progress
ralph status

# Watch test results live
ralph run --verbose 2>&1 | grep -E "(PASSED|FAILED|ERROR|iteration)"

# If something goes wrong
git reset --hard HEAD        # restore last checkpoint
ralph clean && ralph run     # fresh attempt
```

---

## 7 · Human-in-the-Loop (Telegram Bot)

Ralph supports live human interaction during a run via Telegram. The agent can pause
and ask you a question mid-loop; you can also send guidance at any time without stopping the run.

### Setup

```bash
# Guided onboarding — creates ralph.bot.yml with your token + chat ID
ralph bot onboard --telegram

# Verify it's configured correctly
ralph bot status

# Send a test message to confirm it works
ralph bot test
```

You'll need:
- A Telegram bot token (from [@BotFather](https://t.me/BotFather))
- Your Telegram chat ID (the bot will detect it automatically during onboard)

### Run with bot enabled

```bash
ralph run -c ralph.bot.yml -p "Help the human"
# or with your PROMPT.md
ralph run -c ralph.bot.yml
```

### Bot provider support

| Provider | Status | Flag |
|----------|--------|------|
| **Telegram** | ✅ Active now | `ralph bot onboard --telegram` |
| **Slack** | 🔜 Coming soon | backend in development |
| **Discord** | 🔜 Coming soon | backend in development |

### ralph.bot.yml config

The included `ralph.bot.yml` has all three providers — Telegram active, Slack/Discord
commented out ready to uncomment when support lands.

Set env vars to keep secrets out of the file:
```bash
# Telegram (now)
export TELEGRAM_BOT_TOKEN="your-token-here"
export TELEGRAM_CHAT_ID="your-chat-id-here"

# Slack / Discord (when support lands)
export SLACK_BOT_TOKEN="xoxb-..."
export SLACK_CHANNEL_ID="C0XXXXXXX"
export DISCORD_BOT_TOKEN="your-token"
export DISCORD_CHANNEL_ID="your-id"
```

### How it works for Python projects

The agent can pause mid-loop to ask things like:

- *"Should I use SQLite or PostgreSQL for this project?"*
- *"There are two ways to structure the API — which do you prefer?"*
- *"Tests are failing on Python 3.12 but passing on 3.11 — should I pin the version?"*

You reply via Telegram and the loop resumes with your answer baked in.

You can also message the bot proactively at any time — e.g. *"switch to using FastAPI instead of Flask"* — and ralph will incorporate it into the next iteration.

### PROMPT.md pattern for bot-aware tasks

```markdown
## Human Guidance
If you are uncertain about any architectural decision, database choice,
or library preference — pause and ask via the bot before proceeding.
Do not make assumptions on ambiguous requirements.
```

---

## Reference files

- `references/python-troubleshooting.md` — fixing common Python-specific ralph failures
- `references/prompt-patterns.md` — advanced PROMPT.md patterns for Python projects
- `PROMPT.md` — a complete working example (URL shortener CLI + API) showing all patterns in action; share this with users who want to see a real PROMPT.md before writing their own
