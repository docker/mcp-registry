# SocialMediaScraper Request Preview

[Official website](https://socialmediascraper.org/) · [API documentation](https://socialmediascraper.org/docs) · [Pinned image source and setup](https://github.com/aistudio12/socialmediascraper-mcp-node/tree/50c4519791139ce8a1388d0ba5118aa3e3ec427b/examples/container)

Maintainer disclosure: SocialMediaScraper supplies the separate data API. This is original AI-assisted MIT client/wrapper code. The catalog icon is the real aistudio12 publisher avatar, not an invented company logo.

## What runs locally

The pinned stdio image searches its bundled dated catalog of 197 operations, inspects a selected operation's input schema, and validates a request preview. It sends no social-data request and needs no account, provider key, model key, volume or configuration secret.

The actual Node tool names are `search_operations`, `inspect_operation`, `preview_request`, and `execute_request`. The last tool remains registered for compatibility but **always refuses execution with this shipped entrypoint**; the execution-related environment settings of the underlying Node adapter are ignored. Its generic upstream tool description is not permission to enable execution in this preview configuration. Overriding or modifying the entrypoint is outside this configuration. This container is not an authentication boundary against someone who controls its command or filesystem.

## Example workflow

1. Search the local operation catalog with a platform or task query.
2. Inspect `tiktok_profile` before choosing parameters.
3. Preview with synthetic input:

```json
{
  "operation_id": "tiktok_profile",
  "parameters": {"handle": "synthetic_handle"},
  "idempotency_key": "docker-catalog-synthetic-001"
}
```

The result includes `request_sent: false`, request metadata and historical snapshot pricing. It is not retrieved user data, a real provider response or a live quote. Unknown operation IDs, unexpected parameters and other schema errors return errors. Do not put passwords or tokens in parameters; supplied identifiers/search text are visible in preview output.

## Manual stdio installation

Use a compatible container runtime and stdio MCP client. No terminal TTY is required:

```sh
docker run --rm -i --network=none --read-only --cap-drop=ALL --security-opt=no-new-privileges ghcr.io/aistudio12/socialmediascraper-mcp-preview@sha256:40e5a9a8cf32412ad04128d8b7176b04261ac8a72e9fba27d9090740c3cd2862
```

The pinned runtime image is `linux/amd64`; other architectures and desktop MCP client GUIs are not tested. The catalog definition disables container networking. Builds/dependency installation and image pulls require network access, separately from local tool invocation. A [fresh anonymous pull and 11 real MCP SDK checks](https://github.com/aistudio12/socialmediascraper-mcp-node/actions/runs/46527539193/job/142232483075) passed, including rejection of execution after synthetic enable/key/budget environment settings. This does not establish Docker Desktop Toolkit GUI behavior or a hosted OAuth endpoint.

## Costs, provenance and limits

MIT preview software is free. Real SocialMediaScraper data retrieval outside this preview configuration is separate and can charge a customer's own authorized funded account. No paid data call, model inference, hosting account, retry loop, pagination or account-level billing cap is implemented or tested here.

The catalog is a historical snapshot; compare the [current OpenAPI](https://socialmediascraper.org/openapi.json) and [pricing](https://socialmediascraper.org/pricing) before independently authorized execution elsewhere. Equal version labels do not establish identical metadata. The [20 task guides](https://github.com/aistudio12/socialmediascraper-mcp/blob/724ae6103d7f12b5212e3e60ad5399f2b64fd36e/docs/skills/index.md) cover broader research use cases and execution limits.

This is a self-built public GHCR image, not a Docker-built/signed image. No Docker signatures, SBOM, provenance certification or automatic security-update claim is made. The published Node v0.1.1 development archive was hash-verified during the build. See the [source security policy](https://github.com/aistudio12/socialmediascraper-mcp-node/security/policy) for reporting security issues.
