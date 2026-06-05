---
name: conventional-commits
description: Use whenever writing a git commit message in this repo. Enforces the grocery-assistant Conventional Commits v1.0.0 format with a task ID and structured summary.
---

# Conventional Commits — grocery-assistant flavor

Every commit message in this repo follows a customized version of
[Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).

## Format

```
<type>: <TASK_ID> <short description>

<one-line summary sentence>.

- <Added/Created/Fixed/Removed ...>.
- <Added/Created/Fixed/Removed ...>.
```

- **type** — one of the allowed types below (lowercase).
- **TASK_ID** — `GA-<NNNN>` (e.g. `GA-0001`). If the work spans multiple tickets, list them
  comma-separated: `GA-0001, GA-0002`.
- **short description** — imperative mood, no trailing period, ≤ 60 chars after the prefix.
- **summary line** — one sentence explaining *why*; ends with a period.
- **bullets** — each starts with a past-tense verb (Added / Created / Fixed / Removed / Updated /
  Renamed), ends with a period. One concrete change per bullet. Aim for 2–5 bullets.
- **no artificial line breaks** — each dash-bullet must be **one physical line** (`\n` only between
  bullets, never inside one).

### Example

```
feat: GA-0001 add Gemini email parsing client

Core LLM integration needed to extract grocery intents from freeform email replies.

- Added GeminiClient in src/services/gemini.py with structured extraction prompt.
- Created EmailIntent Pydantic model in src/models/intent.py.
- Added unit tests covering quantity change, skip, and new-product cases.
```

## Allowed types

| Type       | When to use it                                                          |
| ---------- | ----------------------------------------------------------------------- |
| `feat`     | A new feature for the user                                              |
| `fix`      | A bug fix for the user                                                  |
| `docs`     | Documentation only                                                      |
| `test`     | Adding or correcting tests, no production code change                   |
| `refactor` | Internal restructure, no behavior change                                |
| `perf`     | Performance improvement, no behavior change                             |
| `style`    | Formatting, whitespace — no logic change                                |
| `build`    | Build system, dependencies, packaging (pyproject.toml, Dockerfile, etc) |
| `ci`       | CI config (.github/workflows, pre-commit hooks)                         |
| `chore`    | Maintenance that doesn't fit elsewhere (gitignore, repo housekeeping)   |
| `revert`   | Reverts a previous commit                                               |

## Breaking changes

Two ways to mark a breaking change (use both for visibility):

1. Append `!` after the type: `feat!: GA-0042 change session JSON schema`
2. Add a footer at the bottom: `BREAKING CHANGE: <what broke and how to migrate>`

## Quick checks before committing

- [ ] Type is one of the allowed values (lowercase)
- [ ] `GA-<NNNN>` task ID is present right after the colon
- [ ] Short description is imperative, ≤ 60 chars, no trailing period
- [ ] Blank line between subject and summary, and another between summary and bullets
- [ ] Summary sentence ends with a period
- [ ] Each bullet starts with a past-tense verb and ends with a period
- [ ] Each bullet is **one physical line** — no wrapping
