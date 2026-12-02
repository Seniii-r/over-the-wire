# Bandit Level 1 → Level 2

**Status:** ✅ Done
**Date completed:** 2026-12-02
**Level page:** https://overthewire.org/wargames/bandit/bandit2.html

> ⚠️ *Reconstructed from the standard solution (terminal history was lost). Verify and tweak to match what I actually did.*

## Login
```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
```

## Goal
The password is in a file called `-` in the home directory.

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `cat ./-` | Read a file literally named `-` |

## Walkthrough
1. `cat -` doesn't work: a lone `-` means "read from stdin", so it just waits for input (Ctrl+C to get out).
2. Give it a path so it's treated as a filename: `./-`.

```bash
cat ./-
```

## Key Takeaways
- `-` is special to many commands (stdin/stdout). Prefixing with `./` makes it an ordinary path.

## Gotchas / What Tripped Me Up
- Running `cat -` and thinking the terminal froze.

---
[⬅ Previous](level-00.md) | [Index](../README.md) | [Next ➡](level-02.md)
