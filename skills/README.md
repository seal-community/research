# Skills

Claude Code skills published by Seal Security.

Each subdirectory is a self-contained skill. Copy into `.claude/skills/` or install with [`npx skills`](https://github.com/vercel-labs/skills) CLI:

```bash
npx skills add seal-community/research --skill {skill-name}
```

## [abandoned-check](abandoned-check/SKILL.md)

Score npm/PyPI/Maven packages for abandonment.

Example output:
```md
**Verdict:** ABANDONED **Score:** 1.0

| Signal         | Evidence                                                                             |
| -------------- | ------------------------------------------------------------------------------------ |
| deprecated     | npm `deprecated` field set ([#3142](https://github.com/request/request/issues/3142)) |
| stale_commits  | `pushed_at` = 2024-08-14 (642 days ago)                                              |
| stale_releases | `2.88.2` published 2020-02-11                                                        |

**Repo:** https://github.com/request/request
```

## [skill-overwrite-protection](skill-overwrite-protection/SKILL.md)

Halt and prompt before a skill install would overwrite an existing skill of the same name.
