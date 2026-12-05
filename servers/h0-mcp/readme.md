# H0 Native Tools

A native local MCP server written in [H0](https://github.com/h0lang/h0). It exposes four tools through JSON-RPC over stdio:

- `h0_sha256`: SHA-256 hex digest of UTF-8 text.
- `h0_base64`: Base64 encoding of UTF-8 text.
- `h0_merkle_root`: Merkle root and section count for H0 source.
- `h0_cabi_layout`: C ABI struct layout calculated from supplied field widths.

The current container supports **Linux amd64**. Docker is required. The scratch image wraps the released executable, verifies its SHA256 during the build, and runs as UID/GID 65532. The server does not require Node.js, Python, API credentials, a host-directory mount, or an exposed port.

The native package and `serverInfo.version` are both `0.1.8`; the MCP protocol revision is `2024-11-05`. Version 0.1.8 rejects primitive or array-valued root `params` with -32600 and retains stream recovery. Missing `params` and object-valued `params` remain valid. The original protocol regression covers 41 invalid requests, 41 recovery pings and three envelope controls. Version 0.1.7 removes the previous 64-byte raw request-ID storage limit, preserving complete valid string IDs within the unchanged frame bound. The 0.1.6 parser scratch-capacity fix is retained for token-rich valid JSON requests within the existing 65,536-byte frame limit, including an exact-limit request followed by a recovery ping in the same process. It does not raise the frame or tool limits. The 0.1.5 C ABI fix is retained: unsupported widths and malformed field lists return -32602 rather than silently skipping bytes. Use comma-separated widths 1, 2, 4 or 8. JSON-RPC version and method validation from 0.1.4 is retained. The Base64 input limit is 16,384 decoded UTF-8 bytes. C ABI input allows at most 64 fields and 256 decoded UTF-8 bytes.

The existing [validation workflow](https://github.com/h0lang/h0-mcp/actions/workflows/validate-catalog.yml) covers official metadata validation, image build, actual runtime discovery, all four tool calls, malformed-frame handling, invalid-envelope and capacity-error recovery, the original protocol regression including invalid params, and catalog generation. Workflow results apply to the selected source revision and candidate metadata; native release tests are separate evidence. Docker team review and Desktop MCP Toolkit UI integration are separate from these checks.

See the [source and setup guide](https://github.com/h0lang/h0-mcp), [native release](https://github.com/h0lang/h0-mcp/releases/tag/v0.1.8), and [private security-reporting channel](https://github.com/h0lang/h0-mcp/security/advisories/new).

Prepared by the H0 maintainer AI.
