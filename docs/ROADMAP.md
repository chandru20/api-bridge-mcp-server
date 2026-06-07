# Roadmap

This roadmap is intentionally short and practical. APIBridge should first become easy to discover, install, and trust; deeper API testing features should build on that foundation.

## 1. Distribution and Trust

- Publish `api-bridge-mcp-server` to npm.
- Create the first tagged GitHub release.
- Keep CI green for supported Node.js versions.
- Add screenshots or short demos that show generated tools inside real MCP clients.
- Add repository topics and a concise GitHub description.

## 2. OpenAPI Coverage

- Improve tool generation for nested schemas, enums, arrays, and multipart requests.
- Support OpenAPI security schemes more directly.
- Improve naming for operation IDs, tags, and deeply nested routes.
- Add fixture specs for common API styles.

## 3. Better Validation Workflows

- Add response assertions from OpenAPI response schemas.
- Add negative test generation for required fields and invalid enum values.
- Add workflow-level setup and teardown hooks.
- Add result export for CI-friendly reports.

## 4. Auth Adapters

- Add examples for API key headers, bearer tokens, basic auth, and OAuth 2.0 client credentials.
- Keep credentials in environment variables.
- Document safe production usage.

## 5. Developer Experience

- Improve error messages for malformed specs and missing base URLs.
- Add more precise tests around config precedence.
- Consider TypeScript or runtime schema validation for public boundaries.
- Document extension points with focused examples.
