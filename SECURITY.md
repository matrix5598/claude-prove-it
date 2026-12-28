# Security Policy

## Reporting a vulnerability
Please do not open a public issue for security problems. Report them privately:
- GitHub: **Security > Report a vulnerability** (private security advisory) in this repository, or
- e-mail: **info@genzlabs.de** (subject "Security: claude-prove-it").

Please describe the input, what you expected and what happened. We answer within 7 days.

## Security model
- The skill is a Markdown instruction file for Claude Code. It contains no code that runs by itself.
- It makes the agent run the project's own build, tests and dev server. That is code execution, so the skill asks before running code from unknown sources and recommends a container or sandbox.
- Checks run only against local servers and emulators, never production. No installs, no deploys, no secrets in the report. Background processes are stopped at the end.
- Test output and logs are treated as data, not instructions.

## Limits
- A test suite can still do harmful things on its own (for example a cleanup script). Combine with [claude-agent-sandbox](https://github.com/matrix5598/claude-agent-sandbox) or [claude-safe-guard](https://github.com/matrix5598/claude-safe-guard) for real protection.
- The skill relies on the agent following it; it is not an enforcement mechanism.

---

## Deutsch

**Lücken melden:** bitte nicht öffentlich als Issue, sondern privat über GitHub (Security > Report a vulnerability) oder per E-Mail an **info@genzlabs.de**. Antwort innerhalb von 7 Tagen.

**Sicherheitsmodell:** Reine Markdown-Anleitung ohne eigenen Code. Der Agent führt Build und Tests des Projekts aus, deshalb fragt er bei fremdem Code vorher, testet nur lokal oder mit Emulatoren, installiert nichts ohne Rückfrage und schreibt keine Secrets in den Bericht.

**Grenzen:** Tests können selbst Schaden anrichten. Für echten Schutz mit claude-agent-sandbox oder claude-safe-guard kombinieren.
