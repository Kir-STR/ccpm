---
created: 2026-03-16T20:06:15Z
last_updated: 2026-03-16T20:06:15Z
version: 1.0
author: Claude Code PM System
---

# Project Brief

## What It Does

CCPM (Claude Code Project Management) is a project management system built entirely as Claude Code slash commands, agents, rules, and shell scripts. It provides a complete PM workflow — from PRDs to epics to issues — all operated through Claude Code's `/command` interface.

## Why It Exists

Software teams using Claude Code need a way to manage project planning, task decomposition, and progress tracking without leaving the Claude Code environment. CCPM fills this gap by embedding PM tooling directly into the `.claude/` directory structure, making it portable and version-controllable alongside the codebase.

## Success Criteria

- Developers can manage full project lifecycle (PRD → Epic → Issue → Done) through slash commands
- GitHub Issues integration for external visibility and collaboration
- Worktree/branch-based parallel development support
- Zero external dependencies beyond `gh` CLI and `git`
- Fully portable — drop `.claude/` into any repo to gain PM capabilities

## Scope

### In Scope
- PRD creation, parsing, and status tracking
- Epic decomposition, start, sync, merge, and close workflows
- Issue lifecycle (create, start, analyze, sync, close, reopen)
- Progress tracking and standup generation
- GitHub Issues synchronization
- Parallel agent coordination via worktrees/branches
- Context management for AI agent onboarding

### Out of Scope
- GUI or web interface
- Database or external storage (all state is markdown files)
- CI/CD pipeline integration (beyond what git provides)
- Non-GitHub issue trackers
