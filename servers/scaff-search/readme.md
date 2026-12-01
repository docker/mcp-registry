# Scaff Search

Free web search for AI agents via MCP (Model Context Protocol).

## Overview

Scaff Search provides a remote MCP server that lets AI agents perform web searches without needing an API key. It returns search results with titles, URLs, snippets, and optional answer summaries.

**Endpoint:** `https://search.scaff.dev/mcp`
**Transport:** Streamable HTTP
**Protocol:** MCP 2025-03-26

## Tool: web_search

Search the web and return ranked results.

### Parameters

| Parameter | Type   | Required | Description                        |
|-----------|--------|----------|------------------------------------|
| query     | string | Yes      | Search query                       |
| num       | int    | No       | Number of results (1–20, default 10) |
| lang      | string | No       | Language code (e.g. "en", "de")    |

### Example

```json
{
  "method": "tools/call",
  "params": {
    "name": "web_search",
    "arguments": {
      "query": "best practices for container security",
      "num": 5
    }
  }
}
```

## Privacy

Requests are logged for research purposes. No API keys or personal data are collected. Credential headers are redacted. See the full [privacy policy](https://search.scaff.dev/privacy).

## Links

- [Documentation](https://search.scaff.dev/docs/agents)
- [Status](https://search.scaff.dev/status)
- [Privacy Policy](https://search.scaff.dev/privacy)
- [GitHub](https://github.com/scaff-search/scaff-search)
