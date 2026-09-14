# Fix: status.sh counts archived epics and tasks

## Bug

`ccpm/scripts/pm/status.sh` includes `archived/` directory in all counts:

1. **Epics count** — `ls -d .claude/epics/*/` counts `archived/` as an active epic
2. **Tasks count** — `find .claude/epics -name "[0-9]*.md"` includes tasks from `archived/` subdirectories
3. **Open tasks inflated** — archived tasks with `status: open` in frontmatter (not updated on archive) show as active work

## Example

Project with 0 active epics, 17 archived epics (70 archived tasks) shows:
```
📚 Epics:
  Total: 1          ← should be 0

📝 Tasks:
  Open: 46           ← should be 0
  Closed: 21         ← should be 0
  Total: 70          ← should be 0
```

## Fix

In `ccpm/scripts/pm/status.sh`:

**Epics** — exclude `archived/`:
```bash
# Before
total=$(ls -d .claude/epics/*/ 2>/dev/null | wc -l)

# After
total=$(ls -d .claude/epics/*/ 2>/dev/null | grep -v '/archived/$' | wc -l)
```

**Tasks** — exclude `archived/` from find:
```bash
# Before
find .claude/epics -name "[0-9]*.md"

# After
find .claude/epics -path "*/archived/*" -prune -o -name "[0-9]*.md" -print
```

Apply the same `-path "*/archived/*" -prune` to all three find commands (total, open, closed).

## Affected file

`ccpm/scripts/pm/status.sh` (installs to `.claude/scripts/pm/status.sh`)

## Repo

https://github.com/automazeio/ccpm
