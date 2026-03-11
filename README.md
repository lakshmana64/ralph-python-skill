# ralph-python-skill

> A public agent skill for automating Python development tasks using [Ralph Orchestrator](https://github.com/mikeyobrien/ralph-orchestrator).

[![Agent Skills](https://img.shields.io/badge/agent--skills-compatible-blue)](https://github.com/mikeyobrien/ralph-orchestrator)
[![Python](https://img.shields.io/badge/python-3.11%2B-green)](https://python.org)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

---

## What this skill does

`ralph-python` teaches any compatible AI agent how to:

- Write production-quality `PROMPT.md` files for Python projects
- Set up verifiable `Done When` criteria (pytest, mypy, ruff, coverage)
- Automate Python workflows — FastAPI apps, CLI tools, TDD loops, ETL pipelines, refactoring
- Debug common Ralph + Python failures
- Use advanced PROMPT.md patterns (milestones, file manifests, self-verification scripts)

It ships with a **complete working example** (`PROMPT.md`) — a URL shortener with FastAPI + Typer + SQLite + full test suite — so you can see exactly what a real prompt looks like before writing your own.

---

## Skills included

| Skill | Description |
|-------|-------------|
| `ralph-python` | Python dev automation with Ralph Orchestrator |

---

## Install

### Claude Code

```bash
/plugin marketplace add lakshmana64/ralph-python-skill
```

Then install from the marketplace browser.

### All agents via `npx skills`

**List available skills in this repo:**
```bash
npx skills add lakshmana64/ralph-python-skill --list
```

**Claude Code:**
```bash
npx skills add lakshmana64/ralph-python-skill \
  --skill ralph-python \
  -a claude-code \
  -y
```

**Gemini CLI:**
```bash
npx skills add lakshmana64/ralph-python-skill \
  --skill ralph-python \
  -a gemini \
  -y
```

**Kimi Code:**
```bash
npx skills add lakshmana64/ralph-python-skill \
  --skill ralph-python \
  -a kimi \
  -y
```

**Qwen Code:**
```bash
npx skills add lakshmana64/ralph-python-skill \
  --skill ralph-python \
  -a qwen \
  -y
```

**OpenAI Codex:**
```bash
npx skills add lakshmana64/ralph-python-skill \
  --skill ralph-python \
  -a codex \
  -y
```

**Cursor:**
```bash
npx skills add lakshmana64/ralph-python-skill \
  --skill ralph-python \
  -a cursor \
  -y
```

**Install for all agents at once:**
```bash
npx skills add lakshmana64/ralph-python-skill \
  --skill ralph-python \
  -a claude-code -a gemini -a kimi -a qwen -a codex -a cursor \
  -y
```

**Local development (from cloned repo):**
```bash
git clone https://github.com/lakshmana64/ralph-python-skill.git
cd ralph-python-skill
npx skills add . --list
npx skills add . --skill ralph-python -a claude-code -y
```

---

## Prerequisites

**Ralph Orchestrator** (Python v1):
```bash
git clone https://github.com/mikeyobrien/ralph-orchestrator.git
cd ralph-orchestrator
uv sync
# or: pip install -e .
```

**Anthropic API key** (for Claude agent):
```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

---

## Quick start

Once the skill is installed, ask your agent:

```
Help me write a PROMPT.md to build a FastAPI app with ralph
```

or

```
Use ralph to set up a TDD loop for my Python CLI tool
```

The agent will use this skill to generate the right `PROMPT.md`, config, and completion criteria for your project.

---

## Skill contents

```
ralph-python/
├── SKILL.md                          # Main skill — always loaded
├── PROMPT.md                         # Working example (URL shortener)
└── references/
    ├── python-troubleshooting.md     # Common failures & fixes
    └── prompt-patterns.md            # Advanced PROMPT.md patterns
```

### Templates included in the skill

| Template | Use case |
|----------|----------|
| New Python package | pip-installable library with pyproject.toml |
| Flask / FastAPI app | REST API with SQLAlchemy + pytest |
| TDD loop | Strict red-green-refactor cycle |
| Refactor | Improve code quality without changing behaviour |
| ETL pipeline | Extract → Transform → Load with pandas/polars |
| CLI tool | Typer/Click tool with entry point |

---

## Example PROMPT.md (included)

The skill ships with a complete example — a URL shortener that demonstrates:

- FastAPI REST API + Typer CLI
- SQLite via SQLAlchemy
- Full pytest suite with coverage
- mypy + ruff checks
- A `verify.sh` self-check script
- Explicit file structure, constraints, and `Done When` criteria

Run it directly:

```bash
cd my-project
ralph init
cp path/to/ralph-python/PROMPT.md ./PROMPT.md   # use the example
ralph run -a claude
```

---

## Human-in-the-Loop (Telegram)

Ralph supports live human interaction during any run via Telegram. The agent can pause and ask you questions mid-loop; you can also send proactive guidance at any time.

**Quick setup:**
```bash
ralph bot onboard --telegram   # guided setup (token + chat ID)
ralph bot status               # verify config
ralph bot test                 # send a test message
ralph run -c ralph.bot.yml     # run with bot enabled
```

The skill includes a ready-made `ralph.bot.yml` template and PROMPT.md patterns for bot-aware Python projects. See `SKILL.md` §7 for full details.

---



Copy these into your `Done When` section:

```markdown
## Done When
- [ ] `pytest tests/` exits 0
- [ ] `pytest --cov=src --cov-fail-under=85` exits 0
- [ ] `mypy src/ --ignore-missing-imports` exits 0
- [ ] `ruff check .` exits 0
- [ ] `ruff format --check .` exits 0
- [ ] `pip install -e .` exits 0
```

---

## Contributing

PRs welcome! To add a new template or fix a troubleshooting entry:

1. Fork the repo
2. Edit `ralph-python/SKILL.md` or the relevant reference file
3. Test it by asking an agent to use the skill on a real Python project
4. Open a PR with a short description of what changed and why

---

## Related

- [ralph-orchestrator](https://github.com/mikeyobrien/ralph-orchestrator) — the orchestrator this skill is built for
- [ralph-hats](https://github.com/mikeyobrien/ralph-orchestrator/tree/main/skills) — official skill for managing ralph hats
- [ralph-loop](https://github.com/mikeyobrien/ralph-orchestrator/tree/main/skills) — official skill for running ralph loops

---

## Agent compatibility

| Agent | Install flag | Skills path |
|-------|-------------|------------|
| **Claude Code** | `-a claude-code` | `.claude/skills/` |
| **Gemini CLI** | `-a gemini` | `.gemini/skills/` |
| **Kimi Code** | `-a kimi` | `~/.config/agents/skills/` |
| **Qwen Code** | `-a qwen` | `.qwen/skills/` |
| **OpenAI Codex** | `-a codex` | `.agents/skills/` |
| **Cursor** | `-a cursor` | `.cursor/skills/` |

All agents share the same `SKILL.md` format — one skill, every agent.

---

## License

MIT
