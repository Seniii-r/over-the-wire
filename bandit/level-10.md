# Bandit Level 10 → Level 11

**Status:** ✅ Done
**Date completed:** 2026-12-02
**Level page:** https://overthewire.org/wargames/bandit/bandit11.html

> ⚠️ *Reconstructed from the standard solution (terminal history was lost). Verify and tweak to match what I actually did.*

## Login
```bash
ssh bandit10@bandit.labs.overthewire.org -p 2220
```

## Goal
`data.txt` contains base64-encoded data.

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `base64 -d` | Decode base64 |

## Walkthrough
1. `cat` it and you'll see base64 (A–Z, a–z, 0–9, `+`, `/`, `=` padding).
2. Decode it.

```bash
base64 -d data.txt
```

## Key Takeaways
- Spot base64 by the character set and the trailing `=`. It's an **encoding**, not encryption.

## Gotchas / What Tripped Me Up
-

---
[⬅ Previous](level-09.md) | [Index](../README.md) | [Next ➡](level-11.md)
