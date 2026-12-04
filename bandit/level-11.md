# Bandit Level 11 → Level 12

**Status:** ✅ Done
**Date completed:** 2026-12-02
**Level page:** https://overthewire.org/wargames/bandit/bandit12.html

> ⚠️ *Reconstructed from the standard solution (terminal history was lost). Verify and tweak to match what I actually did.*

## Login
```bash
ssh bandit11@bandit.labs.overthewire.org -p 2220
```

## Goal
`data.txt` has every letter rotated by 13 positions (ROT13).

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `tr` | Translate characters from one set to another |

## Walkthrough
1. Map A–Z to N–ZA–M, and the same for lowercase.

```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

## Key Takeaways
- `tr SET1 SET2` maps characters one to one. ROT13 is its own inverse.

## Gotchas / What Tripped Me Up
-

---
[⬅ Previous](level-10.md) | [Index](../README.md) | [Next ➡](level-12.md)
