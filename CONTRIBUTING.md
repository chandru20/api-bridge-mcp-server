# Contributing

Thanks for considering a contribution to APIBridge MCP Server.

The most useful contributions are focused examples, reproducible OpenAPI parsing issues, auth adapters, and small pull requests that improve generated MCP tools without changing unrelated behavior.

## Development Setup

```bash
git clone https://github.com/chandru20/api-bridge-mcp-server.git
cd api-bridge-mcp-server
npm install
npm run check
npm test
```

Demo API setup:

```bash
cd demo-api
npm install
npm start
```

## Before Opening a Pull Request

Run:

```bash
npm run check
npm test
npm audit --omit=dev
```

If your change touches the demo API, also run:

```bash
cd demo-api
node --check server.js
npm audit --omit=dev
```

## Pull Request Guidelines

- Keep the scope narrow.
- Include a short explanation of the use case.
- Add or update tests when changing parsing, config precedence, generated schemas, or workflow behavior.
- Add a minimal OpenAPI example when reporting parser or generation problems.
- Do not commit secrets, private OpenAPI specs, generated databases, logs, or local package locks.

## Good First Issues

- OpenAPI specs that produce awkward tool names.
- Missing authentication examples.
- MCP client setup documentation.
- Additional demo specs for common API shapes.
- Validation tests for response assertions and workflow failures.

## Reporting Bugs

Include:

- APIBridge version or commit SHA.
- Node.js and npm versions.
- The command or MCP client configuration used.
- A minimal OpenAPI spec that reproduces the problem.
- Expected behavior and actual behavior.

If the issue involves a private API, reduce the spec to the smallest safe example before sharing it.
