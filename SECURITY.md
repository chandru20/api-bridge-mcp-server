# Security Policy

## Supported Versions

Security fixes are currently targeted at the latest release on the `main` branch.

## Reporting a Vulnerability

Please do not open a public GitHub issue for a vulnerability.

Use GitHub private vulnerability reporting if it is enabled for this repository. If it is not enabled, contact the maintainer through GitHub and share only enough information to establish a private reporting channel.

Useful report details:

- affected APIBridge version or commit SHA
- Node.js version
- operating system
- minimal reproduction steps
- impact and affected data
- any relevant OpenAPI snippet with secrets removed

## Safe Usage

APIBridge runs API requests from your local machine through an MCP client. Treat OpenAPI specs, API keys, and generated logs as sensitive.

- Do not commit API keys or private OpenAPI specs.
- Prefer environment variables for credentials.
- Review generated tools before allowing an MCP client to call sensitive production APIs.
- Use read-only or test credentials where possible.
- Keep verbose logging disabled unless debugging.
- Check `logs/` before sharing bug reports.

## Scope

Security issues in downstream APIs, MCP clients, or user-provided OpenAPI documents are outside the project scope unless APIBridge mishandles them in a way that creates additional risk.
