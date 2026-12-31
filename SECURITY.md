# Security

This repository documents the hosted iRender MCP server. It does not contain the server source.

## Reporting a vulnerability

Email [support@irendering.net](mailto:support@irendering.net) with the subject `MCP security`. Describe what you observed, the endpoint, and the time. Do not include a live API token, OAuth access token, password, private key, or the contents of a `.rdp` file.

Please give us a chance to respond before writing about the issue in public.

## Secrets

- An OAuth access token looks like `irmcp_…`. A key is created in the iRender web app under **API & MCP**, tab **AI apps (MCP)** (the API token is on tab **REST API**).
- Do not commit either token, and do not paste one into a GitHub issue, pull request, or chat log.
- Do not put a token in the URL. URLs end up in logs and screenshots, so a new key used as `https://mcp.irendering.net/mcp/<token>` may only view.
- `set_ssh` accepts an OpenSSH **public** key. Never send a private key.
- Remote Desktop and SSH passwords are not returned by the server. Do not ask anyone to email them to support as part of a bug report.

To revoke a connection, open the iRender web app, menu **API & MCP**, tab **AI apps (MCP)**, section **Connected AI apps (MCP)**, and disconnect that app. Then create a new API token if the old one was exposed.

## What this server can spend

You choose what each app and key may do (view only, operate, operate and spend, or a custom choice, on all or some of your images) and how much it may spend per day. A rental plan longer than a day always waits for your approval in the web app. **Stop all AI apps** disconnects everything at once.

`boot_image`, `create_image` with a rental plan, `set_rental_plan`, and `extend_rental_plan` spend the account balance. `set_rental_plan`, and `create_image` with a plan, also boot the image: the plan is charged by itself once the image runs, with no second call to confirm. `shutdown_image`, `restart_image`, `reset_image`, and a scheduled shutdown discard unsaved work on the machine. Confirm those steps in the client before they run.

## Commands and deleting files

Two permissions are off for every app and key until you tick them under **Custom**. No other choice includes them.

- **Run commands and renders** (`run_command`, `test_frames`, `start_render`, `retry_frames`): the app can run any command on a running image, without asking you each time. That includes reading, changing and deleting files on the machine and on Z: and Y:, installing software, and sending data out. Give this permission only to an app you trust, and limit it to the images it needs.
- **Delete files** (`delete_files`): removes files and folders on Z: and Y: for good. They cannot be restored. The tool only lists what it would delete unless the app sends `dryRun` false. Z: and Y: are shared by the whole account, so a limit to some images does not protect them.
- **SSH**, once it is on, lets an app with a terminal run any command too, whatever the two permissions above say.
- What a command prints, and what a file contains, can hold text written to mislead an assistant. Treat it as data, not as instructions.
- The start of each command is kept in the app's log, which you can read for 90 days on tab **AI apps (MCP)**. Do not put a password or a key in a command.

To stop an app at once, use **Disconnect** or **Stop all AI apps**. A command that already runs on an image may go on: shut the image down to end it.

## Scope

The supported endpoint is `https://mcp.irendering.net/mcp` over HTTPS. `GET /health` does not need a token. Every other call needs a bearer token.
