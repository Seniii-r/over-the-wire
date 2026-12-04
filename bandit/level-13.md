# Bandit Level 13 → Level 14

**Status:** ✅ Done
**Date completed:** 2026-12-02
**Level page:** https://overthewire.org/wargames/bandit/bandit14.html

> ⚠️ *Reconstructed from the standard solution (terminal history was lost). Verify and tweak to match what I actually did.*

## Login
```bash
ssh bandit13@bandit.labs.overthewire.org -p 2220
```

## Goal
There's no password this time, just a private SSH key (`sshkey.private`) that logs in as bandit14.

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `scp` | Copy files over SSH |
| `ssh -i` | Log in with a specific private key |

## Walkthrough
1. You can no longer SSH to localhost from inside the server, so copy the key down to your own machine.
2. Log in as bandit14 with `-i`.
3. On Windows, OpenSSH refuses keys that other users can read, so lock down the file's permissions.

```bash
# from PowerShell on my machine
scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private .
icacls .\sshkey.private /inheritance:r /grant:r "$($env:USERNAME):R"
ssh -i .\sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org

# then, as bandit14, grab the password for later
cat /etc/bandit_pass/bandit14
```

## Key Takeaways
- Key-based auth: the private key stays with you, and the public key sits in `~/.ssh/authorized_keys` on the server.
- `scp` uses **capital** `-P` for the port, unlike `ssh`.

## Gotchas / What Tripped Me Up
- "UNPROTECTED PRIVATE KEY FILE" means the permissions are too open. Fix them with `chmod 600` on Linux or `icacls` on Windows.

---
[⬅ Previous](level-12.md) | [Index](../README.md) | [Next ➡](level-14.md)
