# Bandit Level 15 → Level 16

**Status:** ✅ Done
**Date completed:** 2026-12-04
**Level page:** https://overthewire.org/wargames/bandit/bandit16.html

## Login
```bash
ssh bandit15@bandit.labs.overthewire.org -p 2220
```

## Goal
Submit the current password to port 30001 on localhost, which uses SSL/TLS encryption.

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `man ncat / man openssl` | Read the docs first |
| `openssl s_client -connect host:port` | Open a TLS connection and talk to it interactively |
| `-crlf` | Send CRLF line endings |
| `-noservername` | Don't send SNI (silences the `Can't use SSL_get_servername` warning) |
| `-quiet` | Hide the certificate/session dump, and the connected-commands mode with it |

## Walkthrough
1. Plain `nc` won't work because the port expects a TLS handshake. `openssl s_client` does the handshake for you.
2. The certificate is **self-signed** (`CN=SnakeOil`), so you'll see `verify error:num=18`. That's expected here and you can ignore it.
3. After the handshake dump, paste the bandit15 password and press Enter. The reply is `Correct!` followed by the bandit16 password.

```bash
bandit15@bandit:~$ man ncat
bandit15@bandit:~$ man openssl

bandit15@bandit:~$ openssl s_client -crlf -connect localhost:30001
# ...cert dump...
R
RENEGOTIATING
ERROR ... can_renegotiate:wrong ssl version

bandit15@bandit:~$ openssl s_client -crlf -connect localhost:30001 -noservername
# (blank line sent)
Wrong! Please enter the correct current password.

bandit15@bandit:~$ openssl s_client -crlf -connect localhost:30001 -noservername
<bandit15 password>
Correct!
<bandit16 password>

# cleaner, no interactive mode at all:
cat /etc/bandit_pass/bandit15 | openssl s_client -connect localhost:30001 -quiet
```

## Key Takeaways
- `openssl s_client` is "netcat for TLS". It's handy for debugging HTTPS and other TLS services and for inspecting certificates.
- `verify error:num=18` = self-signed cert. In real life that's a red flag. Here it's fine.
- TLS 1.3 doesn't support renegotiation at all, which is why the `R` command errored.

## Gotchas / What Tripped Me Up
- **Connected commands:** in interactive mode, a line starting with `R` triggers renegotiation, `Q` quits and `k`/`K` does a key update. Hitting one of those is what caused `RENEGOTIATING` / `ERROR`. Fix it with `-quiet` (or `-ign_eof`), or by piping the password in.
- An empty line counts as a wrong password and closes the connection, so paste the password before pressing Enter.

---
[⬅ Previous](level-14.md) | [Index](../README.md) | [Next ➡](level-16.md)
