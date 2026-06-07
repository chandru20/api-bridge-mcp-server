# APIBridge MCP Server

[![CI](https://github.com/chandru20/api-bridge-mcp-server/actions/workflows/ci.yml/badge.svg)](https://github.com/chandru20/api-bridge-mcp-server/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Turn any OpenAPI specification into local MCP tools for API testing from Claude Desktop, Cursor, VS Code, and other MCP clients.

APIBridge reads an OpenAPI YAML or JSON file, generates MCP tools for the documented endpoints, and runs as a local stdio MCP server. It is built for developers who already have an API contract and want their AI coding tools to inspect, call, test, and validate that API without hand-writing one MCP tool per endpoint.

## Why APIBridge?

- **OpenAPI in, MCP tools out**: point the server at `openapi.yml` and get generated endpoint tools such as `list_users`, `create_user`, and `delete_product`.
- **Local-first**: requests run from your machine through a stdio MCP server. API keys stay in your MCP client environment.
- **Works with existing API workflows**: use the OpenAPI `servers[0].url`, override it with `--base-url`, or put shared settings in `apibridge.config.json`.
- **Useful beside existing tools**: Postman and Bruno are great manual clients; Schemathesis and Dredd are contract test runners. APIBridge fills a different gap: exposing OpenAPI-backed API actions to MCP clients and AI assistants.
- **No generated code to maintain**: tools are generated at startup from the spec, so changes in the OpenAPI file are reflected without committing generated files.

## Project Status

APIBridge is an early open-source project. The current release is best for development, demos, local API validation, and internal API workflows. The immediate roadmap is focused on stronger OpenAPI coverage, richer auth adapters, better workflow assertions, and npm/GitHub release automation.

## Requirements

- Node.js `20.17.0` or newer
- npm
- An OpenAPI 3.x YAML or JSON file
- An MCP client such as Claude Desktop, Cursor, VS Code, or another stdio-compatible client

## Quick Start From Source

```bash
git clone https://github.com/chandru20/api-bridge-mcp-server.git
cd api-bridge-mcp-server
npm install
npm run check
npm test
```

Start the included demo API:

```bash
cd demo-api
npm install
npm start
```

In another terminal, start the MCP server against the demo OpenAPI file:

```bash
node index.js demo-api/sample-api.yml
```

The server listens on stdio for an MCP client. For direct local development, use an MCP client config like the examples below.

## npm Usage

The package name is prepared as `api-bridge-mcp-server`. After the first npm publish, users can run it without cloning the repo:

```bash
npx -y api-bridge-mcp-server /absolute/path/to/openapi.yml
```

With an explicit API base URL and API key:

```bash
npx -y api-bridge-mcp-server /absolute/path/to/openapi.yml \
  --base-url https://api.example.com \
  --api-key "$API_KEY"
```

The package also exposes the short CLI alias:

```bash
apibridge /absolute/path/to/openapi.yml
```

## MCP Client Configuration

### Claude Desktop

Using a local checkout:

```json
{
  "mcpServers": {
    "apibridge": {
      "command": "node",
      "args": [
        "/absolute/path/to/api-bridge-mcp-server/index.js",
        "/absolute/path/to/openapi.yml"
      ],
      "env": {
        "API_BASE_URL": "https://api.example.com",
        "API_KEY": "your-api-key"
      }
    }
  }
}
```

Using npm after publishing:

```json
{
  "mcpServers": {
    "apibridge": {
      "command": "npx",
      "args": [
        "-y",
        "api-bridge-mcp-server",
        "/absolute/path/to/openapi.yml"
      ],
      "env": {
        "API_BASE_URL": "https://api.example.com",
        "API_KEY": "your-api-key"
      }
    }
  }
}
```

### Cursor

Create or update `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "apibridge": {
      "command": "npx",
      "args": [
        "-y",
        "api-bridge-mcp-server",
        "/absolute/path/to/openapi.yml"
      ],
      "env": {
        "API_BASE_URL": "https://api.example.com",
        "API_KEY": "your-api-key"
      }
    }
  }
}
```

### VS Code

Add APIBridge to your MCP user configuration:

```json
{
  "servers": {
    "apibridge": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "api-bridge-mcp-server",
        "/absolute/path/to/openapi.yml"
      ],
      "env": {
        "API_BASE_URL": "https://api.example.com",
        "API_KEY": "your-api-key"
      }
    }
  }
}
```

Source-controlled examples are available in [`examples/`](examples/).

## CLI

```bash
node index.js [options] [openapi-file]
```

Options:

- `-o, --openapi <file>`: OpenAPI YAML or JSON file
- `-c, --config <file>`: configuration file, defaulting to `apibridge.config.json`
- `-b, --base-url <url>`: override the OpenAPI `servers[0].url`
- `-k, --api-key <key>`: bearer token for API calls
- `-v, --verbose`: enable debug, HTTP, and file logging
- `-h, --help`: show help

Configuration precedence:

1. CLI flags and environment variables such as `API_BASE_URL`
2. `apibridge.config.json`
3. OpenAPI `servers[0].url`
4. Default `http://localhost:3000/api`

## Generated Tools

Core tools:

- `ping_api`: check API reachability
- `validate_api`: run broad endpoint validation
- `run_workflow`: execute generated CRUD workflows
- `get_metrics`: inspect server request metrics

Generated endpoint tools depend on the OpenAPI file. For the demo spec, APIBridge creates tools such as:

- `list_users`
- `create_user`
- `get_user`
- `update_user`
- `delete_user`
- `list_products`
- `create_product`

## Demo

The repo includes a demo Express API and OpenAPI spec under [`demo-api/`](demo-api/).

```bash
cd demo-api
./demo.sh
```

Demo assets are available in [`docs/images/`](docs/images/), including a walkthrough GIF:

![MCP in Action](https://raw.githubusercontent.com/chandru20/api-bridge-mcp-server/main/docs/images/mcp_in_action.gif)

## Configuration File

`apibridge.config.json` is optional. Use it for shared defaults:

```json
{
  "name": "APIBridge Demo MCP Server",
  "version": "1.1.0",
  "apiBaseUrl": "http://localhost:3000/api",
  "openApiFile": "demo-api/sample-api.yml",
  "timeout": 10000,
  "retryAttempts": 3,
  "enableLogging": false,
  "enableMetrics": true,
  "endpoints": {},
  "workflows": {}
}
```

Run with a custom config:

```bash
node index.js --config apibridge.config.json
```

## Development

```bash
npm install
npm run check
npm test
npm audit --omit=dev
```

Demo API checks:

```bash
cd demo-api
npm install
node --check server.js
npm audit --omit=dev
npm start
```

## Project Structure

```text
.
├── index.js
├── src/
│   ├── api/                # MCP server setup
│   ├── config/             # config loading and precedence
│   ├── services/           # OpenAPI parsing and workflow generation
│   ├── tools/              # core and generated MCP tools
│   └── utils/              # HTTP client, CLI parser, logger
├── demo-api/               # Express/SQLite demo API
├── examples/               # MCP client config examples
├── test/                   # parser/workflow/tool schema tests
└── docs/                   # images and project docs
```

## Roadmap

See [`docs/ROADMAP.md`](docs/ROADMAP.md).

Near-term priorities:

- publish the first npm package
- add tagged GitHub releases
- expand OpenAPI auth/security scheme support
- add response assertion workflows
- add more public API examples
- improve generated tool naming for complex specs

## Contributing

Issues, examples, and focused pull requests are welcome. Start with [`CONTRIBUTING.md`](CONTRIBUTING.md).

Good first contributions:

- OpenAPI specs that do not generate clean tools
- auth scheme examples
- MCP client setup improvements
- workflow assertion ideas
- documentation fixes

## Security

Do not commit API keys or private OpenAPI specs. See [`SECURITY.md`](SECURITY.md) for vulnerability reporting and safe usage guidance.

## License

MIT. See [`LICENSE`](LICENSE).
