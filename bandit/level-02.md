# Bandit Level 2 → Level 3

**Status:** ✅ Done
**Date completed:** 2026-12-02
**Level page:** https://overthewire.org/wargames/bandit/bandit3.html

> ⚠️ *Reconstructed from the standard solution (terminal history was lost). Verify and tweak to match what I actually did.*

## Login
```bash
ssh bandit2@bandit.labs.overthewire.org -p 2220
```

## Goal
The password is in a file whose name contains spaces (current version: `--spaces in this filename--`).

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `ls` | See the exact filename |
| `cat -- <file>` | `--` ends option parsing, so what follows is a filename |
| `quotes / Tab` | Keep a name with spaces as one argument |

## Walkthrough
1. Spaces split the name into several arguments, so quote it or press Tab to autocomplete.
2. If the name starts with `--`, `cat` reads it as an option. Use `./` or `--` before it.

```bash
cat ./"--spaces in this filename--"
# or
cat -- "--spaces in this filename--"
```

## Key Takeaways
- Quote names with spaces. `--` means "no more options after this".
- Tab completion escapes awkward names for you.

## Gotchas / What Tripped Me Up
- Older write-ups show the file as `spaces in this filename` with no dashes, because the level was changed later.

---
[⬅ Previous](level-01.md) | [Index](../README.md) | [Next ➡](level-03.md)
