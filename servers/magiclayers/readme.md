Docs: https://glama.ai/mcp/connectors/app.magiclayers/magiclayers

MagicLayers converts PNG, JPEG, and WebP images into editable layered Photoshop
PSDs. Connect over Streamable HTTP at `https://magiclayers.app/mcp`. Tool
discovery requires no account or OAuth.

Use `convert` with `dry_run: true` to validate an image without creating a task.
For a real conversion, use `prepare_conversion` to obtain a private task
reference, then pass that reference and the original image to `convert`.
Keep the task reference private for status, payment verification, and downloads.

Submitting a conversion returns a quote and does not charge the user. When
payment is required, `checkout` returns a private link for the user to complete
a one-time purchase. Use `verify_payment` and `status` to track the task,
then call `download` when the PSD is ready.

[MagicLayers](https://magiclayers.app/) · [Official MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/app.magiclayers%2Fmagiclayers/versions/1.0.0)
