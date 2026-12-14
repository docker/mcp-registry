Docs: https://github.com/norman-finance/norman-mcp-server#readme

Connect your books to your assistant. Start with a read-only question.

- Germany: Which transactions still need a receipt before I prepare a DATEV export?
- Poland: Which operations were excluded from the JPK register last month, and why?

Ask for a review without making changes. Available actions depend on the selected
company, market, permissions and reporting period. Review changes and submissions
separately.

A [Norman account](https://app.norman.finance/sign-up) is required. Connect to
`https://mcp.norman.finance/mcp` using Streamable HTTP and authorize access through
Norman OAuth. Tools are discovered dynamically after authentication; no local
server or Docker image is required.
