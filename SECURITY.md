# Security Policy

## Reporting a vulnerability

Please report security issues **privately** — do not open a public issue with exploit details.
Preferred: GitHub's **"Report a vulnerability"** button under the **Security** tab. Otherwise open a
minimal public issue requesting a private channel.

## Scope

Login Guard is a **self-contained simulator**. It does not connect to any real service, accept real
credentials, or open network sockets — it generates fake login attempts in-process and writes a log
file. Its attack surface is therefore limited to:

- the command-line arguments you pass it, and
- the log-file path you choose (it appends to the path you give).

There are no secrets, no authentication, and no network I/O to attack. Please keep that scope in
mind when reporting.
