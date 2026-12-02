# Bandit Level 4 → Level 5

**Status:** ✅ Done
**Date completed:** 2026-12-02
**Level page:** https://overthewire.org/wargames/bandit/bandit5.html

> ⚠️ *Reconstructed from the standard solution (terminal history was lost). Verify and tweak to match what I actually did.*

## Login
```bash
ssh bandit4@bandit.labs.overthewire.org -p 2220
```

## Goal
The password is in the only human-readable file in the `inhere` directory.

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `file` | Detect what kind of data a file contains |
| `find` | Search for files. `-exec` runs a command on each result |

## Walkthrough
1. There are 10 files, `-file00` to `-file09`, and most contain binary data.
2. Run `file` on all of them. The one that says `ASCII text` is the answer.
3. Cat that file. Use `./` because the name starts with `-`.

```bash
cd inhere
file ./*
# or with find:
find . -type f -exec file {} +
cat ./-file0X   # the one reported as ASCII text
```

## Key Takeaways
- `find` locates files and `file` tells you what's inside them. They're a useful pair.
- Same `./` trick as Level 1 for dash-prefixed names.

## Gotchas / What Tripped Me Up
- `find -readable` sounds like "human-readable" but only checks read permission. Every file passes.

---
[⬅ Previous](level-03.md) | [Index](../README.md) | [Next ➡](level-05.md)
