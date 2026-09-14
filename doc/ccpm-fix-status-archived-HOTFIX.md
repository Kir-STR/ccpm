# Hotfix: status.sh считает архивные эпики и задачи

> PR: https://github.com/automazeio/ccpm/pull/1021
> Пока PR не принят, примените патч вручную.

## Файл

`.claude/scripts/pm/status.sh`

## Патч

**Строка ~23** — подсчёт эпиков, добавить `| grep -v '/archived/$'`:

```bash
# было
total=$(ls -d .claude/epics/*/ 2>/dev/null | wc -l)

# стало
total=$(ls -d .claude/epics/*/ 2>/dev/null | grep -v '/archived/$' | wc -l)
```

**Строки ~32-34** — подсчёт задач, заменить три команды `find`:

```bash
# было
total=$(find .claude/epics -name "[0-9]*.md" 2>/dev/null | wc -l)
open=$(find .claude/epics -name "[0-9]*.md" -exec grep -l "^status: *open" {} \; 2>/dev/null | wc -l)
closed=$(find .claude/epics -name "[0-9]*.md" -exec grep -l "^status: *closed" {} \; 2>/dev/null | wc -l)

# стало
total=$(find .claude/epics -path "*/archived/*" -prune -o -name "[0-9]*.md" -print 2>/dev/null | wc -l)
open=$(find .claude/epics -path "*/archived/*" -prune -o -name "[0-9]*.md" -print 2>/dev/null | xargs grep -l "^status: *open" 2>/dev/null | wc -l)
closed=$(find .claude/epics -path "*/archived/*" -prune -o -name "[0-9]*.md" -print 2>/dev/null | xargs grep -l "^status: *closed" 2>/dev/null | wc -l)
```

## Применение одной командой

```bash
sed -i.bak \
  -e "s|ls -d .claude/epics/\*/ 2>/dev/null | wc -l|ls -d .claude/epics/*/ 2>/dev/null | grep -v '/archived/\$' | wc -l|" \
  -e 's|find .claude/epics -name "\[0-9\]\*.md" 2>/dev/null|find .claude/epics -path "*/archived/*" -prune -o -name "[0-9]*.md" -print 2>/dev/null|g' \
  -e 's|-exec grep -l "^status: \*open" {} \\;|| xargs grep -l "^status: *open"|' \
  -e 's|-exec grep -l "^status: \*closed" {} \\;|| xargs grep -l "^status: *closed"|' \
  .claude/scripts/pm/status.sh
```
