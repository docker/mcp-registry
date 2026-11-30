# Arteon Tools MCP Server

Arteon Tools is a free remote MCP server with 8 read-only tools. It needs no account or API key and allows 60 requests per minute per IP.

## Tools

- **convert_units**: converts a number between about 1,200 units in 10 quantities, including pixels at a chosen DPI, typography units and data sizes.
- **list_units**: lists quantities and their units.
- **count_text**: counts words, characters, sentences and paragraphs and estimates reading time.
- **check_readability**: returns Flesch, Flesch-Kincaid and Gunning FOG scores.
- **check_contrast**: calculates the WCAG 2.2 contrast ratio with AA and AAA results.
- **convert_color**: converts a color between 37 formats, including HEX, RGB, HSL and OKLCH.
- **convert_roman_numerals**: converts between Roman numerals and Arabic numbers.
- **search_tools**: finds the right Arteon tool page for a task.

## Connection

Endpoint: `https://arteontools.com/mcp` (Streamable HTTP, no authentication).

Setup guides for 21 apps: https://arteontools.com/ai-assistants
