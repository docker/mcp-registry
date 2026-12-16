# Firedrill

[Connect a coding agent](https://docs.firedrill.run/agents/setup)
· [Docs](https://docs.firedrill.run)

Firedrill tests web apps with AI users. Each AI user has its own persona and
goal, uses your app in a real browser, on localhost or a deployed address, and
reports what happened: where it succeeded, struggled or gave up, with evidence
and next steps. Results are simulated behaviour, not measured human behaviour,
and there is no pass or fail.

Through this MCP server, a coding agent such as Claude Code, Codex or Cursor can
start a test, wait for it, read the findings, fix what the AI users ran into and
run the same AI users again.

Connect to `https://mcp.firedrill.run` over Streamable HTTP. A Firedrill
account and browser OAuth sign-in are required. Tool discovery is dynamic; no
static credential belongs in this catalog. The OAuth secret and environment
names in the catalog are Docker's standard OAuth storage identifiers, not
instructions to paste a token into chat.

The MCP server can't reach your computer. To test an app on localhost, share it
with the Firedrill CLI (`npx @firedrill-run/cli tunnel 3000`) and pass the
printed address to Firedrill.

Firedrill is a hosted service. This submission contains only public connector
metadata and documentation.

[Privacy](https://firedrill.run/privacy) · [Terms](https://firedrill.run/terms)
· [Support](mailto:support@firedrill.run)
