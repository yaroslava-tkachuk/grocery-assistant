# `.claude/` — Claude Code configuration

This directory is the project-scoped Claude Code workspace. Everything here is checked into git and
shared with anyone who clones the repo (except `settings.local.json`, which is per-user).

## Layout

```
.claude/
├── README.md              ← this file
├── settings.json          ← shared project settings (permissions, env, hooks)
├── settings.local.json    ← per-user overrides (gitignored)
├── agents/                ← project subagents (.md files with YAML frontmatter)
├── skills/                ← project skills (each skill = a folder with SKILL.md)
└── commands/              ← project slash commands (.md files, invoked as /name)
```

## Where to put what

| You want to add…                                     | Put it in              | Invoke as                |
| ---------------------------------------------------- | ---------------------- | ------------------------ |
| A specialized helper Claude can delegate to          | `agents/<name>.md`     | Automatic via Agent tool |
| A repeatable workflow/recipe (e.g. "review-pr")      | `skills/<name>/SKILL.md` | Automatic when relevant or `/<name>` |
| A canned prompt you'll type yourself                 | `commands/<name>.md`   | `/<name>`                |
| Permissions, env vars, hooks, model overrides        | `settings.json`        | (loaded automatically)   |
| Long-form project knowledge                          | `../CLAUDE.md` or [../docs/](../docs/) | (CLAUDE.md auto-loads) |

## Agents (`agents/`)

A subagent is a markdown file with YAML frontmatter describing when Claude should delegate to it.
Example skeleton:

```markdown
---
name: my-agent
description: One-line description of when to use this agent.
tools: Read, Grep, Bash
model: sonnet
---

System prompt for the subagent goes here.
```

## Skills (`skills/`)

Each skill lives in its own subdirectory. The entry point is `SKILL.md`:

```
skills/
└── review-function/
    ├── SKILL.md           ← required: name, description, instructions
    └── checklist.md       ← optional supporting files
```

`SKILL.md` frontmatter:

```markdown
---
name: review-function
description: Use when reviewing Cloud Function changes — checks error handling, API auth, idempotency.
---

Step-by-step instructions for the skill…
```

## Commands (`commands/`)

A slash command is a markdown file whose name becomes the command. `commands/sync-deps.md` →
`/sync-deps`. The body is the prompt Claude executes when you invoke it.

## Documentation

- **Short, always-relevant context:** [../CLAUDE.md](../CLAUDE.md) — auto-loaded into every Claude
  Code session. Keep it tight: stack, layout, conventions, common commands. **No meta-text** (don't
  explain to Claude what CLAUDE.md is — it already knows). Aim for under ~150 lines; long content
  belongs in [../docs/](../docs/) and should be linked, not inlined.
- **Long-form docs, runbooks, design notes:** [../docs/](../docs/) — linked from `CLAUDE.md` so
  Claude knows they exist without pre-loading them.
