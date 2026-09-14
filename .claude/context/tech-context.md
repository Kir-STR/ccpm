---
created: 2026-03-16T20:06:15Z
last_updated: 2026-03-16T20:06:15Z
version: 1.0
author: Claude Code PM System
---

# Tech Context

## Technology Stack

### Primary Language
- **Markdown** — All commands, rules, agents, and documentation are markdown files interpreted by Claude Code
- **Bash** — Shell scripts for automation and GitHub CLI operations

### Runtime Requirements
- **Claude Code** — The AI CLI tool that executes slash commands
- **Git** — Version control and branch/worktree management
- **GitHub CLI (`gh`)** — GitHub Issues synchronization
- **Bash-compatible shell** — For script execution

### No Build System
This is not a compiled application. It's a collection of markdown command definitions and bash scripts that Claude Code interprets at runtime. There is no:
- Package manager (no package.json, requirements.txt, etc.)
- Build step or compilation
- Test framework (testing is done via the `/testing:run` command within Claude Code)
- CI/CD pipeline

## Development Tools

### Configuration
- `.claude/ccpm.config` — Bash script for GitHub repo detection
- `.claude/settings.local.json` — Claude Code permissions (whitelisted CLI commands)
- `.claude/settings.json.example` — Template for settings

### Permissions Model
The `settings.local.json` whitelists specific bash commands:
- Git operations: `git`, `gh`
- File operations: `cat`, `find`, `grep`, `ls`, `mv`, `rm`, `sed`, `touch`, `tree`
- Build tools: `npm`, `npx`, `pnpm`, `pytest`, `python`, `mvn`, `gradle`, `dotnet`, `cargo`, `go`, `swift`, `flutter`, `bundle`, `ctest`, `make`
- Custom scripts: `.claude/scripts/pm/*`, `.claude/scripts/test-and-log.sh`

## Architecture

### Command Execution Model
1. User types `/pm:command-name` in Claude Code
2. Claude Code loads `.claude/commands/pm/command-name.md`
3. The markdown file contains instructions that Claude Code follows
4. Instructions may invoke bash scripts, read/write files, or call `gh` CLI

### State Management
- All state is stored as markdown files with YAML frontmatter
- No database — the filesystem IS the database
- Git provides version history and branching
- GitHub Issues provides external synchronization

### Cross-Platform
- Designed for Unix-like systems (Linux, macOS, WSL)
- Currently running on Windows (MSYS/Git Bash)
- Path handling accommodates Windows paths
