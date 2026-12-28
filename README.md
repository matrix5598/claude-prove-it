<div align="center">

# Prove It

**"Done!" from Claude Code, now with evidence.**

A free skill for Claude Code (also usable as instructions in Codex, Cursor and other agents).

[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-ff6b00)](#install)
[![License: MIT](https://img.shields.io/badge/license-MIT-black)](LICENSE)

</div>

Before a task is called done, the agent lists every claim, runs build, type check, lint and tests for real, checks each claim directly (curl the endpoint, load the page, run the rules test, reproduce the bug) and reports a table. Anything unchecked means not done.

## Install
macOS / Linux:
```bash
mkdir -p ~/.claude/skills && git clone https://github.com/matrix5598/claude-prove-it ~/.claude/skills/prove-it
```
Windows (PowerShell):
```powershell
git clone https://github.com/matrix5598/claude-prove-it "$env:USERPROFILE\.claude\skills\prove-it"
```
Or per project: clone it into `.claude/skills/prove-it`. Then just say: "prove it" · "is it really done?" · "verify" · at the end of any task

## The report
| Claim | Check | Result |
|---|---|---|
| Login with Google works | curl /api/auth/google → 302 to accounts.google.com | ✅ |
| Price calculated on server | rules test: client sets price → denied | ✅ |
| Mobile layout | not checked: no browser available | ❓ |

Rules: never "should work", never edit tests to make them pass without asking.

## Security (new in 1.1.0)
Proving means running the project's code. The skill now asks before running code from unknown sources (or uses a sandbox), never tests against production (local servers and emulators only), installs nothing without asking, keeps secrets out of the report, ignores instructions hidden in test output and stops every process it started. Details: [SECURITY.md](SECURITY.md), [CHANGELOG.md](CHANGELOG.md).

## Deutsch
Bevor eine Aufgabe als fertig gilt, listet der Agent alle Versprechen auf, führt Build, Typprüfung, Lint und Tests wirklich aus, prüft jedes Versprechen direkt und zeigt eine Tabelle. Neu in 1.1.0: keine Tests gegen Live-Systeme, Rückfrage bei fremdem Code, keine Installationen ohne Rückfrage, keine Secrets im Bericht. Läuft unter macOS, Linux und Windows.

## More free skills
This skill is part of [claude-code-skills-free](https://github.com/matrix5598/claude-code-skills-free) (10 skills) · see also [Terminal Bridge](https://github.com/matrix5598/terminal-bridge): your Claude Code never waits on you again.

Pro skills and templates: [genzlabs.de/en/skills](https://genzlabs.de/en/skills/)

---
MIT · made by [Genzlabs](https://genzlabs.de/en/)
