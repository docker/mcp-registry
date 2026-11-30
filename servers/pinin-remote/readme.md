Docs: https://pinin.ai/developers/docs

Pinin restores historical photographs over MCP. The models run on Pinin's own
servers; this entry connects to the hosted endpoint at
`https://pinin.ai/api/mcp`.

## Tools

| Tool | What it does |
| --- | --- |
| `pinin_restore_photo` | Queue a restoration of one image: repair damage, colorize, deblur, upscale. |
| `pinin_get_restoration` | Read one job's status; finished jobs carry signed download URLs. |
| `pinin_list_restorations` | List jobs for the account, newest first, to find one by name or date. |
| `pinin_download_restoration` | Download a finished result as bytes, when the client cannot fetch a URL. |
| `pinin_cancel_restoration` | Cancel a job that has not finished. |
| `pinin_get_account` | Plan, credits remaining, and whether the key may restore. |
| `pinin_get_usage` | Credits spent over a period, per mode. |
| `pinin_list_modes` | The restoration modes available to this account. |

## Authentication

A Pinin API key from https://pinin.ai/developers, sent as
`Authorization: Bearer pnn_live_...`. The endpoint is read-protected: without a
key it answers 401 with `X-Auth-Scheme: api-key`. It does not run an OAuth flow.

API access requires an active Enterprise plan. Free helpers above -
`pinin_list_modes`, `pinin_get_account`, `pinin_get_usage`, `pinin_get_restoration`,
`pinin_list_restorations`, `pinin_download_restoration`, `pinin_cancel_restoration` -
cost nothing; a restoration costs one credit, charged when the job settles and
refunded automatically if it fails.

A local stdio bridge exists for clients that prefer no remote connection:
`npx -y pinin-mcp` with `PININ_API_KEY` set (MIT, https://github.com/UmbertoBiz/pinin-mcp).
