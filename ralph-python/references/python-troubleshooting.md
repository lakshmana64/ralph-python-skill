# Python-Specific Ralph Troubleshooting

## Agent installs wrong Python version

Add to PROMPT.md constraints:
```markdown
## Constraints
- Use Python 3.11+ only
- Use `uv` for dependency management, not bare pip
- Virtual environment: `.venv/` in project root
```

## Tests pass but coverage check fails

```markdown
## Done When
- [ ] `pytest tests/ --cov=src --cov-report=term-missing --cov-fail-under=80` exits 0
```
Lower the threshold or add to constraints:
```markdown
## Constraints
- Coverage threshold is 80%, not 100% — integration test gaps are acceptable
```

## Agent keeps changing public API

Be explicit in PROMPT.md:
```markdown
## Constraints
- Do NOT rename, remove, or change the signature of any existing public function
- Only ADD new code or modify internals
```

## mypy errors agent can't resolve

```markdown
## Constraints
- Use `# type: ignore` comments sparingly and only where third-party stubs are missing
- Run `mypy --ignore-missing-imports src/` (not strict mode)
```

## uv vs pip confusion

```markdown
## Constraints
- Package manager: uv only (`uv add`, `uv run pytest`, `uv sync`)
- Do NOT use `pip install` directly
```

## Agent writes tests that test implementation details

```markdown
## Constraints
- Tests must test behaviour, not implementation
- Do not import private functions (prefixed with `_`) in tests
- Use fixtures for shared setup, not repeated copy-paste
```

## Import errors after refactor

```markdown
## Done When
- [ ] `python -c "import <your_package>"` exits 0 with no output
- [ ] All existing import paths still work
```

## Secrets accidentally hardcoded

```markdown
## Constraints
- Never hardcode API keys, passwords, or tokens
- Use environment variables: `os.environ.get("KEY")` or `python-dotenv`
- Check: `grep -r "sk-" src/` should return nothing
```

## Agent doesn't stop looping

Common cause: `Done When` criteria are ambiguous. Make them machine-verifiable:

Bad:
```
- The code looks clean
- Tests are comprehensive
```

Good:
```
- [ ] `pytest tests/` exits with code 0
- [ ] `ruff check .` exits with code 0
- [ ] `mypy src/` exits with code 0
```
