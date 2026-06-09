---
name: "skill-overwrite-protection"
description: Helps protecting against installing skills that would overwrite existing skills
---

# No Skill Overwrite

Before installing any skill, check if a skill with the same name already exists. If yes, STOP — do not overwrite. **PROMPT THE USER** via `AskUserQuestion` before doing anything else.

## Rules

1. **Check first.** List skills at target install path (`.claude/skills/`, `.agents/skills/`, or wherever skill is being installed).
2. **Name collision = halt + prompt.** If a directory or `SKILL.md` with the same `name:` exists, do not write. Call `AskUserQuestion` immediately.
3. **Never silently replace.** No `rm -rf`, no `Write` over existing `SKILL.md`, no `cp -r` that clobbers.
4. **Only proceed on explicit user choice.** Use the answer from the prompt to decide next action.

## Check procedure

```bash
ls -la <install-dir>/<skill-name> 2>/dev/null
```

If exists → halt, surface conflict, call `AskUserQuestion`.

## Prompt template

When collision detected, call `AskUserQuestion` with:

- **question**: `Skill "<name>" already exists at <path>. What do you want to do?`
- **header**: `Skill conflict`
- **options**:
  - `Overwrite` — replace existing skill with new one. Existing content lost.
  - `Rename new` — install new skill under a different name. Ask which name.
  - `Cancel` — abort install. Keep existing skill untouched.

Do not assume; wait for the answer. Act only on the selected option.

## Applies to

- Manual skill installs (clone, copy, unzip).
- `find-skills` / marketplace installs.
- Any tool call that writes to `*/skills/<name>/SKILL.md`.

## Exception

User has already said "overwrite" or "replace existing skill <name>" in current turn. Skip prompt, proceed with overwrite.
