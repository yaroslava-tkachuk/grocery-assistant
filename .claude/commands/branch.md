---
name: branch
description: Produce a properly formatted git branch name following the branch-naming skill. Never creates the branch — outputs only the name.
---

Produce a single git branch name following the format defined in
[.claude/skills/branch-naming/SKILL.md](../skills/branch-naming/SKILL.md). Load that skill before
doing anything else.

Free-form arguments after the slash command: `$ARGUMENTS`

Parse the arguments to extract:

1. **prefix** — one of: feat, fix, docs, test, refactor, perf, style, build, ci, chore, revert.
   If not provided, ask the user once.
2. **task ID** — pattern `GA-\d{4,}`. If not provided, ask once. If the user can't provide one,
   use `GA-XXXX` as a placeholder.
3. **description** — everything else. Convert to lowercase kebab-case, strip filler words
   (`a`, `the`, `some`), keep it 3–6 words.

Output **only** the branch name on a single line inside a fenced code block. No preamble, no
postamble.

```
<prefix>/<TASK_ID>-<short-kebab-description>
```

Hard rules:

- **Never** run `git checkout -b`, `git branch`, `git switch`, or any state-changing git command.
  Read-only ops only (`git status`, `git branch --show-current`, `git log`).
- Validate the final name against
  `^(feat|fix|docs|test|refactor|perf|style|build|ci|chore|revert)/GA-[0-9]+-[a-z0-9-]+$`.
  If it fails, fix it before outputting.
- The branch name is one physical line — no wrapping, no spaces inside.
