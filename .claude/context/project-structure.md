---
created: 2026-03-16T20:06:15Z
last_updated: 2026-03-16T20:46:41Z
version: 1.1
author: Claude Code PM System
---

# Project Structure

## Root Directory

```
ccpm/
├── CLAUDE.md                  # Project instructions for Claude Code
├── CLAUDE.md.bak              # Backup of CLAUDE.md
├── doc/                       # Documentation and task files
│   ├── ccpm-fix-status-archived-TASK.md
│   └── ccpm-fix-status-archived-HOTFIX.md
└── .claude/                   # Core CCPM system
    ├── ccpm.config            # GitHub repo detection config (bash)
    ├── settings.local.json    # Claude Code permission settings
    ├── settings.json.example  # Example settings template
    ├── agents/                # AI agent definitions
    ├── commands/              # Slash command definitions
    ├── context/               # Project context documentation
    ├── epics/                 # Epic tracking data (empty in template)
    ├── hooks/                 # Git/bash hooks
    ├── prds/                  # PRD storage (empty in template)
    ├── rules/                 # Operational rules and standards
    └── scripts/               # Shell script automation
```

## Key Directories

### `.claude/commands/` — Slash Commands
Organized by namespace:
- `pm/` — 30+ project management commands (epic-*, issue-*, prd-*, status, etc.)
- `context/` — 3 context management commands (create, prime, update)
- `testing/` — 2 test commands (prime, run)
- Root: `code-rabbit.md`, `prompt.md`, `re-init.md`

### `.claude/agents/` — Agent Definitions
- `code-analyzer.md` — Code analysis agent
- `file-analyzer.md` — File analysis agent
- `parallel-worker.md` — Parallel work coordination
- `test-runner.md` — Test execution agent

### `.claude/rules/` — Operational Rules
- `agent-coordination.md` — Multi-agent parallel work rules
- `branch-operations.md` — Git branch management
- `worktree-operations.md` — Git worktree management
- `datetime.md` — DateTime handling standards
- `frontmatter-operations.md` — YAML frontmatter patterns
- `github-operations.md` — GitHub CLI patterns
- `path-standards.md` — File path privacy/portability
- `standard-patterns.md` — Common command patterns
- `strip-frontmatter.md` — Frontmatter removal for GitHub
- `test-execution.md` — Test running patterns
- `use-ast-grep.md` — AST-based code search

### `.claude/scripts/` — Shell Scripts
- `pm/` — 13 PM automation scripts (status, search, validate, etc.)
- Root: `check-path-standards.sh`, `fix-path-standards.sh`, `test-and-log.sh`
- `hooks/` — `bash-worktree-fix.sh`

## File Naming Patterns

- Commands: `{action}.md` or `{entity}-{action}.md` (e.g., `epic-start.md`, `issue-close.md`)
- Scripts: Match command names (e.g., `status.sh` for `/pm:status`)
- Rules: `{topic}.md` (e.g., `datetime.md`, `path-standards.md`)
- Data dirs: `epics/`, `prds/` — populated at runtime, empty in template

## Data Flow

1. **PRDs** → stored in `.claude/prds/`
2. **Epics** → decomposed from PRDs, stored in `.claude/epics/{epic-name}/`
3. **Issues** → created within epics, synced to GitHub Issues
4. **Progress** → tracked in epic update files, synced via `/pm:epic-sync`
