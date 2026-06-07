# Changelog

All notable changes to APIBridge MCP Server are documented here.

This project follows semantic versioning where practical.

## [1.1.0] - Unreleased

### Added

- Added npm-ready package metadata for `api-bridge-mcp-server`.
- Added `api-bridge-mcp-server` and `apibridge` executable aliases.
- Added CI workflow for syntax checks, tests, audits, and demo API smoke tests.
- Added manual npm publish workflow for maintainers.
- Added copy-ready MCP client configuration examples for Claude Desktop, Cursor, and VS Code.
- Added project roadmap, contribution guide, and security policy.
- Added config regression tests for base URL precedence and verbose logging behavior.

### Changed

- Upgraded root runtime dependencies to current releases.
- Upgraded demo API dependencies to current releases, including Express 5.
- Updated the README around a clearer OpenAPI-to-MCP value proposition.
- Aligned package license metadata with the MIT license file.
- Raised the supported Node.js version to `20.17.0` or newer.

### Fixed

- Fixed Express 5 catch-all route compatibility in the demo API.
- Fixed OpenAPI server URL precedence so explicit CLI/env/config base URLs are respected.
- Fixed `ConfigManager.get()` so explicit falsy values are preserved.
- Fixed verbose logging so it is disabled by default and enabled by `--verbose`.
- Awaited async logger initialization during server startup.

## [1.0.0] - 2025-07-21

### Added

- Initial APIBridge MCP server implementation.
- OpenAPI YAML/JSON parsing.
- Dynamic MCP tool generation for API endpoints.
- Core tools for API ping, validation, workflows, and metrics.
- Demo Express/SQLite API and sample OpenAPI specification.
- Initial workflow generation tests.
