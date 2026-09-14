---
created: 2026-03-16T20:06:15Z
last_updated: 2026-03-16T20:06:15Z
version: 1.0
author: Claude Code PM System
---

# Product Context

## Target Users

### Primary: Developers using Claude Code
- Solo developers managing their own project workflow
- Small teams using Claude Code for development
- Anyone who wants PM tooling that lives in their repo

### Secondary: AI Agents
- Claude Code agents that need to understand project context
- Parallel worker agents coordinating on shared codebases

## Core User Needs

1. **Plan work** — Create PRDs and break them into actionable tasks
2. **Track progress** — Know what's done, in-progress, and blocked
3. **Stay organized** — Manage epics and issues without leaving the terminal
4. **Sync externally** — Keep GitHub Issues updated for team visibility
5. **Parallelize** — Run multiple agents on different parts of an epic
6. **Onboard fast** — New sessions/agents understand project context immediately

## Use Cases

### Solo Developer Workflow
1. Write a PRD with `/pm:prd-new`
2. Parse it into epics with `/pm:prd-parse`
3. Decompose an epic into issues with `/pm:epic-decompose`
4. Start working with `/pm:epic-start` + `/pm:issue-start`
5. Track progress with `/pm:status` and `/pm:standup`
6. Close when done with `/pm:issue-close` + `/pm:epic-close`

### Team Collaboration
1. PRDs and issues sync to GitHub Issues for team visibility
2. Multiple developers can work on different issues in the same epic
3. Standup reports generated from actual progress data

### Agent Orchestration
1. Epic decomposed into parallel work streams
2. Multiple agents assigned to different streams
3. Coordination via commit messages and progress files
4. Human resolves any conflicts

## Product Requirements

- **No setup burden** — Drop `.claude/` into a repo, start using commands
- **Offline-first** — All core functionality works without internet
- **GitHub optional** — Sync features require GitHub, but local workflow doesn't
- **Transparent state** — All data is human-readable markdown
- **Non-destructive** — Never lose work; defer conflicts to humans
