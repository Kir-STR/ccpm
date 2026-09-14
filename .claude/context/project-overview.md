---
created: 2026-03-16T20:06:15Z
last_updated: 2026-03-16T20:06:15Z
version: 1.0
author: Claude Code PM System
---

# Project Overview

## Features

### PRD Management
- `/pm:prd-new` — Create new Product Requirements Documents
- `/pm:prd-parse` — Parse PRDs into epics and issues
- `/pm:prd-edit` — Edit existing PRDs
- `/pm:prd-list`, `/pm:prd-status` — List and check PRD status

### Epic Workflow
- `/pm:epic-decompose` — Break epics into issues with analysis
- `/pm:epic-start` / `/pm:epic-start-worktree` — Start work (branch or worktree mode)
- `/pm:epic-sync` — Sync epic progress with GitHub
- `/pm:epic-merge` — Merge completed epic back to main
- `/pm:epic-close` — Close completed epics
- `/pm:epic-list`, `/pm:epic-show`, `/pm:epic-status` — Inspection commands
- `/pm:epic-edit`, `/pm:epic-refresh`, `/pm:epic-oneshot` — Management commands

### Issue Lifecycle
- `/pm:issue-start` — Begin work on an issue
- `/pm:issue-analyze` — Deep analysis of issue requirements
- `/pm:issue-sync` — Sync issue status with GitHub
- `/pm:issue-close` — Close completed issues
- `/pm:issue-edit`, `/pm:issue-reopen`, `/pm:issue-show`, `/pm:issue-status` — Management commands

### Project Visibility
- `/pm:status` — Overall project status
- `/pm:standup` — Generate standup report
- `/pm:in-progress` — Show active work
- `/pm:blocked` — Show blocked items
- `/pm:next` — Suggest next task
- `/pm:search` — Search across PM artifacts
- `/pm:validate` — Validate PM data integrity

### Context Management
- `/context:create` — Initialize project context documentation
- `/context:prime` — Load context for new sessions
- `/context:update` — Update context after changes

### Utilities
- `/pm:init` — Initialize PM structure in a repo
- `/pm:import` — Import external issues
- `/pm:clean` — Clean up stale PM artifacts
- `/pm:sync` — Full synchronization with GitHub

## Current State

The system is functional with a complete set of 40+ slash commands, 4 agents, 10 rules, and 17 shell scripts. It operates as a template that can be dropped into any repository.

## Integration Points

- **GitHub Issues** — Bidirectional sync via `gh` CLI
- **Git** — Branch/worktree management for parallel work
- **Claude Code** — Native slash command interface
