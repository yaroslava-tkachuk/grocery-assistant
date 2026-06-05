---
name: branch-naming
description: Use whenever creating a new git branch in this repo. Enforces the grocery-assistant branch naming convention that mirrors Conventional Commits.
---

# Git branch naming — grocery-assistant flavor

Branch names mirror the [conventional-commits](../conventional-commits/SKILL.md) convention.

## Format

```
<type>/<TASK_ID>-<short-kebab-description>
```

- **type** — one of the allowed prefixes below (lowercase). All prefixes match the
  conventional-commit type verbatim (`feat`, `fix`, `docs`, …).
- **TASK_ID** — `GA-<NNNN>` (e.g. `GA-0001`). Required. For multi-ticket work, pick the primary
  ticket and list the others in the PR description.
- **short-kebab-description** — lowercase, hyphen-separated, 3–6 words. Characters allowed:
  `[a-z0-9-]` only. No underscores, no slashes, no dots, no uppercase, no spaces.

### Examples

```
feat/GA-0001-setup-repo-skeleton
fix/GA-0042-gmail-webhook-retry
docs/GA-0017-update-architecture-diagram
chore/GA-0099-bump-ruff
refactor/GA-0123-split-gemini-client
```

## Allowed prefixes

| Prefix      | Use for                                            |
| ----------- | -------------------------------------------------- |
| `feat/`     | New feature work                                   |
| `fix/`      | Bug fix                                            |
| `docs/`     | Documentation only                                 |
| `test/`     | Test additions or corrections                      |
| `refactor/` | Internal restructure, no behavior change           |
| `perf/`     | Performance improvement                            |
| `style/`    | Formatting only — rarely worth a dedicated branch  |
| `build/`    | Build, deps, packaging                             |
| `ci/`       | CI / pre-commit hook config                        |
| `chore/`    | Maintenance, housekeeping                          |
| `revert/`   | Reverts a previous commit or PR                    |

Pick the prefix that matches the **primary intent** of the work — same rule as for commits.

## Description rules

- Lowercase only — `setup-repo-skeleton`, not `Setup-Repo-Skeleton`.
- Hyphens between words — never underscores or camelCase.
- 3–6 words. Aim for ≤ 40 chars total (prefix + task id + description); if it doesn't fit, the
  description is too verbose.
- Use concrete nouns/verbs from the work itself. Avoid vague filler: `improvements`, `updates`,
  `stuff`, `things`, `misc`.
- Drop articles (`a`, `the`).

## Quick checks before pushing the branch

- [ ] Prefix is one of the allowed values, lowercase, followed by `/`
- [ ] `GA-NNNN` task ID is right after the prefix, separated from the description by a `-`
- [ ] Description is lowercase kebab-case, 3–6 words
- [ ] Branch name uses only `[a-z0-9/-]` (no `_`, `.`, ` `, or uppercase)
- [ ] Matches the regex `^(feat|fix|docs|test|refactor|perf|style|build|ci|chore|revert)/GA-[0-9]+-[a-z0-9-]+$`

## Anti-patterns (don't do)

- `GA-0001-setup-repo-skeleton` — missing type prefix.
- `feat/setup-repo-skeleton` — missing task ID.
- `feat/GA-0001_setup_repo_skeleton` — underscores instead of hyphens.
- `feat/GA-0001-Setup-Repo-Skeleton` — mixed case.
- `feat/GA-0001` — no description.
- `feature/GA-0001-setup-repo-skeleton` — wrong prefix (`feature` not `feat`).
