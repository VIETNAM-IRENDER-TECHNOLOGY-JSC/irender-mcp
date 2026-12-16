# Security

This repository documents the hosted iRender MCP server. It does not contain the server source.

## Reporting a vulnerability

Email [support@irendering.net](mailto:support@irendering.net) with the subject `MCP security`. Describe what you observed, the endpoint, and the time. Do not include a live API token, OAuth access token, password, private key, or the contents of a `.rdp` file.

Please give us a chance to respond before writing about the issue in public.

## Secrets

- An OAuth access token looks like `irmcp_…`. An API token is created in the iRender app under **iRender APIs**.
- Do not commit either token, and do not paste one into a GitHub issue, pull request, or chat log.
- Do not put a token in the URL you commit. `https://mcp.irendering.net/mcp/<token>` is for a local client that can only store one address.
- `set_ssh` accepts an OpenSSH **public** key. Never send a private key.
- Remote Desktop and SSH passwords are not returned by the server. Do not ask anyone to email them to support as part of a bug report.

To revoke a connection, open the iRender web app, menu **iRender APIs**, section **Connected AI apps (MCP)**, and disconnect that app. Then create a new API token if the old one was exposed.

## What this server can spend

`boot_image`, `create_image` (when a rental plan is attached, and again when the image boots), `set_rental_plan`, and `extend_rental_plan` spend the account balance. `shutdown_image`, `restart_image`, `reset_image`, and a scheduled shutdown discard unsaved work on the machine. Confirm those steps in the client before they run.

## Scope

The supported endpoint is `https://mcp.irendering.net/mcp` over HTTPS. `GET /health` does not need a token. Every other call needs a bearer token.
