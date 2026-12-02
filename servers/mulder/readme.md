# Mulder

Mulder is a local digital forensics and incident response server. Use it with a trusted MCP client to scan staged evidence, extract records from supported artifacts, and search an on-disk case database. The bundled catalog profile uses stdio and disables the server container's network. The local workflow requires no credentials.

## Prepare the directories

- **Evidence directory** (`evidence_dir`) is an existing absolute directory on the Docker daemon host, mounted read-only at `/evidence`. Copy only the files you intend to inspect into a dedicated staging directory. Use a directory without symlinks or nested mounts. Docker MCP Gateway uses Docker's `-v …:ro` bind syntax, which can expose nested filesystems and can leave them writable on older Linux kernels.
- **Cases directory** (`cases_dir`) is a separate existing absolute directory on the Docker daemon host. It must be outside the evidence tree, and neither directory may contain or resolve into the other. Give container UID/GID `1000:1000` read, write, and traverse access to the cases directory and any existing case files. With ordinary Linux UID mapping, an administrator can prepare a new directory with `install -d -m 0700 -o 1000 -g 1000 /absolute/cases`. With user namespaces or rootless Docker, use the mapped host identity. Case databases and audit logs persist in this directory when the server exits.

On Docker Desktop, share both paths with the Docker VM. If Gateway enforces an allowed-path policy, authorize the staged evidence path for read-only access and the exact cases path for writable access. For the Gateway CLI these settings are `MCP_GATEWAY_DOCKER_BIND_ALLOWED_PATHS` and `MCP_GATEWAY_DOCKER_BIND_ALLOW_WRITABLE_PATHS`.

## Try a local case

Mulder keeps the active case in the server process. For a manual Gateway launch, pass `--long-lived` so the Gateway reuses the process across calls in the same MCP session. Docker's registry generator currently drops the per-server setting that would enable this automatically. See [Docker MCP Registry issue #4889](https://github.com/docker/mcp-registry/issues/4889).

Place a synthetic syslog file named `auth.log` in the staged evidence directory. Use `scan_evidence` with `evidence_path` set to `/evidence` and a new `case_id`. Call `run_loose_logs` on `/evidence/auth.log`, then call `search` for text from the fixture. In a later Gateway session, use `open_case` with the same case ID to resume.

The catalog launch uses ordinary container permissions. Disk operations that require filesystem mounting through FUSE and enrichment that requires network access are outside this profile. The [Mulder 1.6.4 usage guide](https://github.com/calebevans/mulder/blob/v1.6.4/docs/usage-guide.md#mcp-only-image) documents the direct Docker launch, including how to exclude nested bind mounts with `bind-recursive=disabled`.
