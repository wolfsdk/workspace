# Security Policy

Thank you for helping keep WolfSuite Workspace and its users safe.

## Reporting a Vulnerability

Please report suspected security vulnerabilities privately rather than opening a public GitHub issue:

- **GitHub Private Vulnerability Reporting (preferred):** [Submit a private advisory](https://github.com/wolfsdk/workspace/security/advisories/new)
- **Email:** `security@wolfie.gg`

Please include the affected package or version, steps to reproduce, expected versus observed behavior, and any minimal synthetic proof-of-concept. Do not include confidential customer documents or live credentials.

We acknowledge security reports within **7 calendar days** and coordinate remediation and disclosure directly with the reporter.

## Scope

This policy covers the open-source packages in `wolfsdk/workspace`, including:

- **Room server & collaboration (`@wolfsdk/server`, `@wolfsdk/workspace`):** access control, room and share-link authorization, actor token isolation, path traversal, and server-side request forgery (SSRF).
- **MCP server (`@wolfsdk/mcp`):** authentication/authorization enforcement and the proposal-approval boundary (agents proposing edits without bypassing human approval).
- **Browser workspace & review components (`@wolfsdk/workspace-app`, `@wolfsdk/review`, `@wolfsdk/sheets`, `@wolfsdk/vba-runtime`):** cross-site scripting (XSS), HTML/SVG sanitization, and sandbox isolation.
- **Document packs & runtime (`@wolfsdk/packs`, `@wolfsdk/runtime`, `@wolfsdk/protocol`):** path safety and integrity verification.

Reports affecting the closed-source `wolf` engine binary or the hosted WolfSuite Cloud service can also be sent to `security@wolfie.gg` (see [wolfsdk.com/security](https://wolfsdk.com/security)).
