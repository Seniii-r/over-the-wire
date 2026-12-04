# Bandit Level 8 → Level 9

**Status:** ✅ Done
**Date completed:** 2026-12-02
**Level page:** https://overthewire.org/wargames/bandit/bandit9.html

> ⚠️ *Reconstructed from the standard solution (terminal history was lost). Verify and tweak to match what I actually did.*

## Login
```bash
ssh bandit8@bandit.labs.overthewire.org -p 2220
```

## Goal
The password is in `data.txt` and is the only line that occurs exactly once.

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `sort` | Sort lines so duplicates end up next to each other |
| `uniq -u` | Print only lines that aren't repeated |

## Walkthrough
1. `uniq` only compares *adjacent* lines, so sort first.
2. Pipe into `uniq -u` and the one unique line is left.

```bash
sort data.txt | uniq -u
```

## Key Takeaways
- `sort | uniq` is the classic pair. `-u` gives unique lines, `-d` gives duplicates and `-c` counts them.

## Gotchas / What Tripped Me Up
- `uniq -u data.txt` without sorting prints almost everything.

---
[⬅ Previous](level-07.md) | [Index](../README.md) | [Next ➡](level-09.md)
