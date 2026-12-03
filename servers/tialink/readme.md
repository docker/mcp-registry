## TiaLink

- Upstream (adapter, MIT): https://github.com/tia-forge/tialink
- Product and download (gateway, commercial): https://tia.hubwiz.com/tia-link
- Install guide for agents: https://github.com/tia-forge/tialink/blob/main/llms-install.md

The container runs `tialink-mcp`, a stdio↔Streamable-HTTP bridge. It needs a running,
licensed TiaLink gateway on the machine that has TIA Portal installed; the bridge itself
holds no project state and adds no tools. `tools.json` in this directory was captured from
a live gateway (TiaLink 1.7.0, 48 tools).
