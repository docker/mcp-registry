# Firedrill

[Set up your coding agent](https://docs.firedrill.run/agents/setup)
· [Agent quickstart](https://firedrill.run/agents)

Firedrill is a simulation platform for AI agents. Run your agent in a simulated
world of apps, data and people, and see what it did, what went wrong and why.
Through this MCP server, a coding agent such as Claude Code, Codex or Cursor can
set up and run simulations of the AI agent you are building: describe the
agent, build a world of simulated apps, data and people, run it, and read the
report.

Connect to `https://mcp.firedrill.run` over Streamable HTTP. A Firedrill
account and browser OAuth sign-in are required. Tool discovery is dynamic; no
static credential belongs in this catalog. The OAuth secret and environment
names in the catalog are Docker's standard OAuth storage identifiers, not
instructions to paste a token into chat.

The MCP connection does not run anything on your computer. Your agent keeps
running in your own process or repository. To run it locally against a
simulated world, use the Firedrill CLI: `npx firedrill-run init` from your
agent's repository. CLI sign-in and MCP sign-in are separate approvals.

Firedrill is a hosted service. This submission contains only public connector
metadata and documentation.

[Privacy](https://firedrill.run/privacy) · [Terms](https://firedrill.run/terms)
· [Support](mailto:support@firedrill.run)
