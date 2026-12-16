Docs: https://github.com/Radarbg/radar-mcp-server

Remote MCP endpoint: `https://radarbg.com/mcp` (streamable-http, dynamic tool discovery; 1,000+ tools).

- Free: 5 tool calls/day per IP, no key needed (`initialize` and `tools/list` are always free).
- Prepaid pass: set `RADAR_API_KEY` to a `$5/$19/$49` key (1,000-100,000 calls) sent as `X-API-Key`.
- Pay-per-call: x402 USDC header on the 27-tool hero loop endpoint `https://radarbg.com/mcp/x402-core`.
- Free trial key: `POST https://radarbg.com/api/trial-key` (100 calls, no card).
