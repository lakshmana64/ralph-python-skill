# Advanced PROMPT.md Patterns for Python Projects

## Pattern 1: Incremental milestones

Break complex tasks into milestones ralph can complete one at a time.
Ralph will keep iterating until all boxes are checked.

```markdown
## Milestones

### Milestone 1 — Core data model
- [ ] `src/models.py` exists with `User`, `Item` dataclasses
- [ ] `pytest tests/test_models.py` exits 0

### Milestone 2 — Business logic
- [ ] `src/service.py` exists with `create_item()`, `get_item()`, `delete_item()`
- [ ] `pytest tests/test_service.py` exits 0

### Milestone 3 — CLI
- [ ] `myapp --help` works after `pip install -e .`
- [ ] `pytest tests/test_cli.py` exits 0
```

## Pattern 2: Explicit file manifest

Tell the agent exactly what files should exist when done:

```markdown
## Expected File Structure
```
src/
  mypackage/
    __init__.py
    models.py
    service.py
    cli.py
tests/
  conftest.py
  test_models.py
  test_service.py
  test_cli.py
pyproject.toml
README.md
```
All files above must exist and be non-empty.
```

## Pattern 3: Automated verification script

Add a `verify.sh` the agent can run to self-check:

```markdown
## Verification
Run `bash verify.sh` — it must exit 0.

Create `verify.sh` with:
```bash
#!/bin/bash
set -e
pip install -e . -q
pytest tests/ --cov=src --cov-fail-under=85 -q
mypy src/ --ignore-missing-imports -q
ruff check . -q
echo "✅ All checks passed"
```
```

## Pattern 4: Preserve + extend

When adding to existing code without breaking anything:

```markdown
## Constraints
- All currently passing tests must continue to pass — run `pytest` before AND after changes
- Do not modify any file in `tests/` that already exists
- New functionality goes in new files or clearly marked new sections
```

## Pattern 5: Performance target

```markdown
## Done When
- [ ] `pytest tests/` exits 0
- [ ] `python benchmark.py` completes in under 2 seconds
- [ ] Memory usage under 100MB (check with `memory_profiler`)
```

## Pattern 6: Documentation-first

```markdown
## Done When
- [ ] All public functions have Google-style docstrings
- [ ] `pdoc src/mypackage` generates HTML without errors
- [ ] README.md has: install instructions, quickstart example, API overview
```
