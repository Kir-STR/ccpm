---
created: 2026-03-16T20:06:15Z
last_updated: 2026-03-16T20:06:15Z
version: 1.0
author: Claude Code PM System
---

# System Patterns

## Architectural Style

**File-based command pattern** — Each slash command is a markdown file containing instructions that Claude Code interprets and executes. The system is essentially a prompt-driven workflow engine.

## Core Design Patterns

### 1. Command-as-Document
Every command is a self-contained markdown file with:
- Instructions for Claude Code to follow
- Preflight validation steps
- Error handling guidance
- Output format specifications

Commands reference shared rules (in `.claude/rules/`) for common behaviors.

### 2. Frontmatter-as-State
All stateful markdown files use YAML frontmatter for metadata:
```yaml
---
name: feature-name
status: in-progress
created: 2026-01-15T14:30:45Z
updated: 2026-01-16T10:00:00Z
---
```
This enables file-based querying without a database.

### 3. Rule Inheritance
Commands reference rules files rather than duplicating logic:
- `datetime.md` — How to get/format timestamps
- `frontmatter-operations.md` — How to read/write frontmatter
- `github-operations.md` — How to interact with GitHub
- `strip-frontmatter.md` — How to clean content for GitHub
- `standard-patterns.md` — Common validation and output patterns

### 4. Script Delegation
Read-heavy or list operations delegate to bash scripts in `.claude/scripts/pm/`:
- `status.sh`, `standup.sh`, `search.sh`, `validate.sh`, etc.
- Keeps command markdown focused on logic, not file parsing

### 5. Hierarchical Data Model
```
PRD → Epic → Issue
```
- PRDs stored in `.claude/prds/{name}.md`
- Epics stored in `.claude/epics/{epic-name}/`
- Issues stored within epic directories
- GitHub Issues provide external mirror

### 6. Sync Pattern
Bidirectional sync between local markdown and GitHub Issues:
- Local → GitHub: Push status, comments, deliverables
- GitHub → Local: Pull state changes, labels
- Conflict resolution deferred to humans

### 7. Parallel Agent Coordination
Multiple agents can work in parallel via:
- **Worktrees** — Isolated working directories per epic
- **Branches** — Shared branch with file-level coordination
- **Stream files** — Progress tracking per agent work stream
- **Analysis files** — Contracts defining agent boundaries

## Data Flow

```
User → /pm:prd-new → .claude/prds/feature.md
     → /pm:prd-parse → .claude/epics/feature/
     → /pm:epic-decompose → issue files + GitHub Issues
     → /pm:epic-start → git branch/worktree
     → /pm:issue-start → development begins
     → /pm:issue-sync → GitHub sync
     → /pm:epic-merge → merge to main
     → /pm:epic-close → cleanup
```

## Error Handling Pattern

Commands follow a consistent pattern:
1. **Fail fast** — Check critical prerequisites only
2. **Clear errors** — `❌ {What failed}: {Exact fix}`
3. **No retries** — Report and let user decide
4. **Graceful degradation** — Continue with what works

## Naming Conventions

- Commands: `{entity}-{verb}` (e.g., `epic-start`, `issue-close`)
- Scripts: `{verb}.sh` or match command name
- Rules: `{topic}.md` descriptive of the standard
- Agents: `{role}.md` descriptive of the capability
