# Bandit Level 9 → Level 10

**Status:** ✅ Done
**Date completed:** 2026-12-02
**Level page:** https://overthewire.org/wargames/bandit/bandit10.html

> ⚠️ *Reconstructed from the standard solution (terminal history was lost). Verify and tweak to match what I actually did.*

## Login
```bash
ssh bandit9@bandit.labs.overthewire.org -p 2220
```

## Goal
The password is in `data.txt`, in one of the few human-readable strings, preceded by several `=` characters.

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `strings` | Pull printable text out of a binary file |
| `grep` | Filter for the `=` markers |

## Walkthrough
1. `data.txt` is mostly binary, so `grep` on its own complains or prints garbage.
2. Use `strings` to extract the readable bits, then grep for `===`.

```bash
strings data.txt | grep '==='
```

## Key Takeaways
- `strings` is the first thing to try on any binary blob. It's useful for CTFs and malware triage.

## Gotchas / What Tripped Me Up
- `grep` directly on the binary just prints "binary file matches".

---
[⬅ Previous](level-08.md) | [Index](../README.md) | [Next ➡](level-10.md)
