---
name: abandoned-check
description: Assess whether an open source package is abandoned. Use when given a package name + ecosystem (npm/pypi/maven) and asked to check maintenance status, or when triaging a package before a vulnerability audit. Returns a verdict with evidence.
allowed-tools:
  - Bash(curl -s https://api.github.com/*)
  - Bash(curl -s https://registry.npmjs.org/*)
  - Bash(curl -s https://pypi.org/*)
  - Bash(curl -s https://search.maven.org/*)
---

# Abandoned package check

Check npm/pypi/maven packages for abandonment. Return a scored verdict with evidence.

## Signals & weights

| Signal                     | Weight | How to detect                                                                                                                                    |
| -------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `archived`                 | 1.0    | GitHub `archived: true` (skip if relocated)                                                                                                      |
| `pypi_inactive_classifier` | 0.7    | PyPI classifier `Development Status :: 7 - Inactive`                                                                                             |
| `deprecated`               | 0.7    | README heading/badge/sentence declares project deprecated/unmaintained; or npm `deprecated` field; skip if relocated                             |
| `bot_only_recent_commits`  | 0.5    | Last 30 commits: zero human authors (bots = login ends in `[bot]` or is `renovatebot`/`pyup-bot`/`snyk-bot`/`scala-steward`); skip if <5 commits |
| `looking_for_maintainers`  | 0.4    | README or GitHub issues contain "looking for maintainer" / "seeking maintainer"                                                                  |
| `stale_commits`            | 0.3    | `pushed_at` > 540 days ago                                                                                                                       |
| `stale_releases`           | 0.2    | Latest release > 540 days ago (fall back to registry publish date)                                                                               |

**Score** = `min(1.0, sum of fired weights)`  
**Verdict**: score ≥ 0.5 → ABANDONED · score < 0.5 → ACTIVE

**Relocation guard**: if README says "repository has moved to" / "all activities now happening in", set `relocated=true` — suppress `archived` and `deprecated`.

## APIs

- GitHub meta: `https://api.github.com/repos/{owner}/{repo}`
- GitHub readme: `https://api.github.com/repos/{owner}/{repo}/readme` (base64, scan first 2000 chars)
- GitHub commits: `https://api.github.com/repos/{owner}/{repo}/commits?per_page=30`
- GitHub latest release: `https://api.github.com/repos/{owner}/{repo}/releases/latest`
- npm: `https://registry.npmjs.org/{name}/latest`
- PyPI: `https://pypi.org/pypi/{name}/json`
- Maven: `https://search.maven.org/solrsearch/select?q=g:{group}+AND+a:{artifact}&rows=1`

## Output

````markdown
## {ecosystem}/{name}

**Verdict:** ABANDONED | ACTIVE  **Score:** {score}

| Signal         | Evidence   |
| -------------- | ---------- |
| {fired reason} | {evidence} |

**Repo:** {url}
````

Only show fired signals. If ACTIVE: replace table with _No abandonment signals found._

## Fallbacks

- No GitHub repo → score from registry signals only
- Rate-limited (403) → skip GitHub signals, note it
- Non-GitHub host → skip GitHub checks, note `host_unsupported`

---

MIT License © 2026 Seal Security
