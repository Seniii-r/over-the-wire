# Bandit Level 3 → Level 4

**Status:** ✅ Done
**Date completed:** 2026-12-02
**Level page:** https://overthewire.org/wargames/bandit/bandit4.html

> ⚠️ *Reconstructed from the standard solution (terminal history was lost). Verify and tweak to match what I actually did.*

## Login
```bash
ssh bandit3@bandit.labs.overthewire.org -p 2220
```

## Goal
The password is in a hidden file in the `inhere` directory.

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `ls -la` | List all files, including hidden ones (names starting with `.`) |
| `cd` | Change directory |

## Walkthrough
1. `ls inhere` shows nothing, because hidden files start with a `.`.
2. `ls -la inhere` reveals it (currently `...Hiding-From-You`).
3. Cat it.

```bash
ls -la inhere
cat inhere/...Hiding-From-You
```

## Key Takeaways
- `-a` shows dotfiles. `-l` gives details (permissions, owner, size).

## Gotchas / What Tripped Me Up
- The name starts with several dots, so tab-complete it rather than typing it.

---
[⬅ Previous](level-02.md) | [Index](../README.md) | [Next ➡](level-04.md)
