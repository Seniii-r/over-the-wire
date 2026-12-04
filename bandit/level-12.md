# Bandit Level 12 → Level 13

**Status:** ✅ Done
**Date completed:** 2026-12-02
**Level page:** https://overthewire.org/wargames/bandit/bandit13.html

> ⚠️ *Reconstructed from the standard solution (terminal history was lost). Verify and tweak to match what I actually did.*

## Login
```bash
ssh bandit12@bandit.labs.overthewire.org -p 2220
```

## Goal
`data.txt` is a hexdump of a file that has been compressed many times over.

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `mktemp -d` | Make a scratch directory under /tmp |
| `xxd -r` | Reverse a hexdump back to binary |
| `file` | Find out which compression comes next |
| `gzip -d / bzip2 -d / tar xf` | Decompress each layer |

## Walkthrough
1. Work in a temp dir, since you can't write to your home directory.
2. `xxd -r` turns the hexdump back into binary.
3. Loop: run `file` on it, rename it to the matching extension, decompress. Repeat until `file` says ASCII text.

```bash
cd $(mktemp -d)
cp ~/data.txt .
xxd -r data.txt > data
file data          # e.g. gzip compressed data
mv data data.gz && gzip -d data.gz
file data          # bzip2 -> bzip2 -d, POSIX tar -> tar xf, ...
# repeat until: ASCII text
cat data8
```

## Key Takeaways
- Let `file` tell you the format. Don't guess from the filename.
- `gzip` wants a `.gz` extension, so rename before decompressing.

## Gotchas / What Tripped Me Up
- It's a lot of layers, so keep track of the newest filename after each `tar xf`.

---
[⬅ Previous](level-11.md) | [Index](../README.md) | [Next ➡](level-13.md)
