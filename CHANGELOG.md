# Changelog

## 1.1.0 (2026-12-28)

Security release. Thanks to the community member who reported security problems in our skills.

### Security
- **Medium:** the skill told the agent to run builds, tests and dev servers without any caution about untrusted code. It now asks first for code from unknown sources and recommends a sandbox.
- **Medium:** checks could be run against production (live APIs, real databases, live Firebase rules). Now local servers and emulators only, no migrations, no deploys.
- **Low:** pasted command output could contain secrets; installs and leftover background processes were not addressed. The report now strips secrets, installs need approval, started processes are stopped.
- **Low:** instructions hidden in test output or logs (prompt injection) were not addressed. They are now treated as data.

### Added
- Section "Safety first" in SKILL.md. Windows hint for `curl.exe` in PowerShell.
- Windows install command (PowerShell). The skill itself is plain Markdown and works the same on macOS, Linux and Windows.
- SECURITY.md with the security model and how to report problems.

## 1.0.0
- First release.
