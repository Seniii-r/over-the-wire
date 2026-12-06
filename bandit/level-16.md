# Bandit Level 16 → Level 17

**Status:** ✅ Done
**Date completed:** 2026-12-06
**Level page:** https://overthewire.org/wargames/bandit/bandit17.html

📝 **My raw notes:** [level-16/my-notes.txt](level-16/my-notes.txt)
💻 **Full terminal session (passwords/key redacted):** [level-16/terminal-log.txt](level-16/terminal-log.txt)

## Login
```bash
ssh bandit16@bandit.labs.overthewire.org -p 2220
```

## Goal
Submit the current password to a port on localhost between **31000 and 32000**. First find which ports are listening, then which of those speak SSL/TLS. Only one gives the next credentials. The rest just echo back whatever you send.

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `man nmap` | Read the manual. The PORT SPECIFICATION section is the one you need |
| `nmap -p 31000-32000 localhost` | Scan a port range for listening services |
| `-T4` | Faster timing template |
| `openssl s_client -connect host:port -quiet` | Talk to a TLS port, without the cert dump or connected-commands mode |
| `ssh -i <key>` | Log in with a private key |

## Walkthrough
1. Read the linked [Port scanner](https://en.wikipedia.org/wiki/Port_scanner) article for the concepts (open/closed/filtered, scan types).
2. Spotted `nmap` in the level's command list and read `man nmap`. `-p <range>` is the option you need.
3. Scanned the range and found **5 open ports**: 31046, 31518, 31691, 31790, 31960.
4. Piped the password into `openssl s_client` on each port:
   - **31046, 31691, 31960**: `unexpected message`, `no peer certificate`, `Cipher is (NONE)` → **not TLS** (plain echo).
   - **31518**: TLS handshake OK (SnakeOil cert), but it's a TLS **echo** server.
   - **31790**: TLS, and it replied `Correct!` with an **SSH private key** → the right one.
5. Saved the key locally and logged in as bandit17 with `ssh -i` (same as Level 13).

```bash
nmap -p 31000-32000 -T4 localhost
cat /etc/bandit_pass/bandit16 | openssl s_client -connect localhost:31790 -quiet
# -> Correct! + -----BEGIN OPENSSH PRIVATE KEY----- ...

# on my machine (PowerShell)
icacls .\level17.key /inheritance:r /grant:r "$($env:USERNAME):R"
ssh -i .\level17.key -p 2220 bandit17@bandit.labs.overthewire.org
```

**Faster way next time:** let nmap identify the services up front, then only test the odd one out.
```bash
nmap -sV -p 31000-32000 localhost   # labels echo vs ssl/echo vs ssl/unknown
```

## Key Takeaways
- **Enumerate before you interact.** Scan, identify, *then* connect.
- How to tell TLS from plain TCP using `openssl s_client`: a completed handshake with a cert and cipher means TLS. `unexpected message` / `Cipher is (NONE)` means plain text.
- `man` pages are underrated. The nmap one had exactly what I needed.

## Gotchas / What Tripped Me Up
- `nmap -p 31000,,` → "port specifications are illegal". Ranges use a dash: `31000-32000`.
- `nmap -O` (OS detection) needs root. Lowercase `-o` is **output to a file**, not OS detection, and the home dir isn't writable.
- On 31518 I left off `-quiet`, so openssl read my piped input as a **connected command** → `KEYUPDATE` / `DONE` instead of an echo.
- Copying the key into Notepad dropped the `-----BEGIN/END OPENSSH PRIVATE KEY-----` lines → `Load key: invalid format`, and SSH fell back to asking for a password. Fix: add the header and footer back, use Unix line endings with a trailing newline, and lock the permissions with `icacls`. Better: `scp` the key down instead of copy-pasting.

---
[⬅ Previous](level-15.md) | [Index](../README.md) | [Next ➡](level-17.md)
