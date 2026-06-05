# grocery-assistant — Project Context for Claude Code

## Stack
- **Python** 3.13+ (version pinned in `.python-version`, deps in `pyproject.toml`)
- **uv** for venv + package install (use `uv pip install …`, not `pip install …`)
- **Google Cloud Functions** (or Cloud Run) for serverless hosting
- **Google Cloud Scheduler** for the weekly trigger
- **Gemini 2.5 Flash** for conversational email parsing
- **Gmail API** for sending and receiving emails
- **Google Drive API** for session + catalog JSON storage
- **Google Docs API** for publishing the final shopping list
- **pre-commit** for formatting, linting, secret scanning

## What this project is
Stateless event-driven automation that collects weekly grocery requests from two people via email,
extracts quantities/skips/new products using Gemini, and publishes a sorted shopping list to a
shared Google Doc.

Full design (user flow, data models, state machine) lives in
[docs/design.md](docs/design.md) — read it on demand, it is not auto-loaded.

## Repo layout
- [src/functions/](src/functions/) — Cloud Function entry points (email webhook, scheduler trigger)
- [src/core/](src/core/) — business logic: session management, list generation, conversation flow
- [src/services/](src/services/) — Google API clients (gmail, drive, docs) and Gemini client
- [src/models/](src/models/) — Pydantic models (Product, Session, Config)
- [infra/cloud-functions/](infra/cloud-functions/) — deployment manifests and Dockerfiles
- [infra/cloud-scheduler/](infra/cloud-scheduler/) — scheduler job configs
- [tests/](tests/) — pytest tests (mirrors `src/` layout)
- [docs/](docs/) — long-form design docs (linked, not auto-loaded)
- [.claude/](.claude/) — Claude Code configuration (agents, skills, commands, settings)

## Conventions
- Use `ruff` for formatting and linting (not black/isort separately).
- Type-check with `mypy --strict`.
- Run `pre-commit run --all-files` before pushing.
- Never commit secrets — `gitleaks` runs in pre-commit but treat it as a backstop, not a primary control.
- All Google API credentials use a service account key locally; Workload Identity in Cloud.

## Common commands
```bash
# Activate venv
source .venv/bin/activate

# Install / sync deps (uv, not pip)
uv pip install -e ".[dev]"

# Run checks
pre-commit run --all-files
pytest
ruff check . && ruff format --check .
mypy src

# Run a Cloud Function locally
functions-framework --target=email_webhook --debug
```
