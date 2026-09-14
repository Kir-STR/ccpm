---
created: 2026-03-16T20:06:15Z
last_updated: 2026-03-16T20:06:15Z
version: 1.0
author: Claude Code PM System
---

# Project Style Guide

## Markdown Command Files

### Structure
Every command file follows this pattern:
1. Title (H1) — Command name
2. Description — What the command does
3. Required Rules — References to rule files
4. Preflight Checklist — Validation steps
5. Instructions — Step-by-step execution logic
6. Output Format — Expected output structure
7. Error Handling — Failure modes and fixes
8. Important Notes — Edge cases and caveats

### Frontmatter
All stateful files use YAML frontmatter:
```yaml
---
name: kebab-case-identifier
status: backlog|in-progress|complete
created: ISO-8601-UTC
updated: ISO-8601-UTC
---
```

## Shell Scripts

### Style
- Bash with `#!/bin/bash` shebang
- Use `set -e` for fail-fast where appropriate
- Quote all variables: `"$var"` not `$var`
- Use `2>/dev/null` for optional checks
- Prefer `||` fallbacks over `if/else` for simple cases

### Naming
- Scripts match their command names where possible
- Use lowercase with hyphens: `epic-list.sh`

## Naming Conventions

### Files
- Commands: `{entity}-{action}.md` (e.g., `epic-start.md`, `issue-close.md`)
- Rules: `{topic}.md` (e.g., `datetime.md`, `path-standards.md`)
- Agents: `{role}.md` (e.g., `test-runner.md`, `parallel-worker.md`)
- Scripts: `{name}.sh` matching the command they support

### Identifiers
- Epic names: `kebab-case` (e.g., `user-authentication`)
- Branch names: `epic/{kebab-case}` (e.g., `epic/user-auth`)
- Issue references: `Issue #{number}` in commit messages

## Output Formatting

### Status Indicators
- `✅` — Success (use sparingly)
- `❌` — Error (always with solution)
- `⚠️` — Warning (only if action needed)
- No emoji for normal informational output

### Error Messages
```
❌ {What failed}: {Exact solution}
```
Example: `❌ Epic not found: Run /pm:prd-parse feature-name`

### Success Messages
```
✅ {Action} complete
  - {Key result 1}
  - {Key result 2}
Next: {Suggested next action}
```

## Code Style Principles

From CLAUDE.md:
- Think carefully, implement the most concise solution
- Change as little code as possible
- Prefer explicit over clever
- Prefer DRY over copy-paste
- "Engineered enough" — not fragile, not over-engineered
- When stuck, stop and reassess

## Path Standards

- Always use relative paths in documentation and GitHub content
- Never expose absolute paths containing usernames
- Reference files from project root: `internal/auth/server.go`
- Cross-project references: `../project-name/file.go`
