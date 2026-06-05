---
name: commit-msg
description: Generate a Conventional Commits message for the currently staged changes. Never commits — outputs only the message text.
---

Produce a single commit message for the **currently staged** changes, following the format defined
in [.claude/skills/conventional-commits/SKILL.md](../skills/conventional-commits/SKILL.md). Load
that skill before doing anything else.

Steps:

1. Run `git diff --cached --stat` and `git diff --cached` to see exactly what is staged.
2. If nothing is staged, say "nothing staged — stage your changes first" and stop. Do not invent
   content from unstaged work.
3. Pick the type that matches the **primary intent** (feat / fix / docs / test / refactor / perf /
   style / build / ci / chore / revert). If the diff genuinely mixes unrelated intents, say so in
   one sentence and suggest splitting — then still produce the best single message.
4. Look at the current branch name for a `GA-NNNN` task id. If none is present, ask the user once
   for the id; if they decline, use `GA-XXXX` as a placeholder.

Output **only** the commit message, inside one fenced code block, with no preamble or postamble:

````
<type>: <TASK_ID> <imperative subject ≤ 60 chars, no trailing period>

<one-line summary ending with a period>.

- <Past-tense verb + concrete change ending with a period>.
- <Past-tense verb + concrete change ending with a period>.
````

Hard rules:

- **Never** run `git commit`, `git add`, or any state-changing git command. Read-only ops only:
  `git diff --cached`, `git status`, `git log`, `git branch --show-current`.
- 2–5 bullets. If the staged diff is small (one logical change), 2 bullets is enough — do not
  pad.
- No marketing language ("nicely", "cleanly", "elegantly"). State what changed and why.
