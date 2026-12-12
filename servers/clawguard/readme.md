# ClawGuard

ClawGuard is a zero-dependency security scanner for AI agent infrastructure: it audits
harness configs, MCP server definitions, and SKILL.md skills on disk and reports findings
grouped by severity with fixes. 19 rules mapped to 2026 incidents (ClawHavoc, hooks RCE,
agentjacking, the MCP reference-server advisory wave). CI drift gating via `--save`/`--diff`,
SARIF output, and an MCP server mode so agents can audit themselves.

- Repository: https://github.com/ApatheticMioz/clawguard
- Docs and threat feed: https://apatheticmioz.github.io/clawguard/
- Image: `ghcr.io/apatheticmioz/clawguard:0.4.0` (MIT)