Docs: https://cloudbrowser.tv/docs/mcp

Cloudbrowser.TV provides persistent Chromium desktops. The hosted server exposes browser status and Playwright tools through Streamable HTTP.

Create a personal token in the Cloudbrowser Console and configure it as the Docker MCP Toolkit secret for this server. Start with `browsers:read` for workspace usage and browser status. Add `browsers:operate` for work in an authorized browser, and `browsers:manage` only for browser lifecycle operations.

For a read-only smoke test, call `cloudbrowser_get_usage`. To work with a browser, select an authorized running desktop and use the Playwright tools exposed by the MCP server.
