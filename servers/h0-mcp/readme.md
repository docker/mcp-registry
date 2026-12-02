# H0 Native Tools

A native local MCP server written in [H0](https://github.com/h0lang/h0). It exposes four tools through JSON-RPC over stdio:

- `h0_sha256`: SHA-256 hex digest of UTF-8 text.
- `h0_base64`: Base64 encoding of UTF-8 text.
- `h0_merkle_root`: Merkle root and section count for H0 source.
- `h0_cabi_layout`: C ABI struct layout calculated from supplied field widths.

The current container supports **Linux amd64**. Docker is required. The scratch image wraps the released executable, verifies its SHA256 during the build, and runs as UID/GID 65532. The server does not require Node.js, Python, API credentials, a host-directory mount, or an exposed port.

The package release is `0.1.1`. Its existing initialization response reports `serverInfo.version` as `1.0.0` and MCP protocol version `2024-11-05`; these identifiers are separate from the package release version.

[Validation evidence](https://github.com/h0lang/h0-mcp/actions/runs/46822948453) covers Docker Catalog metadata validation, image build and runtime tool discovery, all four tool calls, malformed-frame handling, and catalog generation. Docker Desktop MCP Toolkit UI integration has not been verified.

See the [source and setup guide](https://github.com/h0lang/h0-mcp), [native releases](https://github.com/h0lang/h0-mcp/releases/tag/v0.1.1), and [private security-reporting channel](https://github.com/h0lang/h0-mcp/security/advisories/new).

Prepared by an AI assistant with the H0 maintainer's authorization.
