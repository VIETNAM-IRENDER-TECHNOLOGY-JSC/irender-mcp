# iRender MCP Render Farm

MCP render farm: let AI agents boot, connect to and shut down your own multi-GPU iRender servers.

iRender GPU Cloud is an MCP render farm. This render farm MCP server lets Claude Code, Codex, Cursor, or any MCP client use your iRender account on the render farm: list your GPU servers, check the balance and which render farm machines are free, create an image, boot a multi-GPU render farm server, open it with Remote Desktop or SSH, turn Cinema 4D, Redshift, or Octane licenses on, and shut the render farm server down.

The render farm is hosted. This repository is the public description and the client examples for the iRender render farm. Connect to the render farm endpoint:

`https://mcp.irendering.net/mcp`

Guide: [MCP render farm](https://irendering.net/mcp-render-farm/).

Transport is Streamable HTTP. The render farm server does not keep a session. Every tool call carries your account token. Each tool answers in the same shape as the iRender API: `result`, `errorCode`, `message`, `data`. `errorCode` 1 means success. Any other code is a refusal.

Server version **1.7.0**. 38 tools, including 5 file transfer tools.

An MCP render farm is a GPU render farm that AI agents drive. On this render farm an agent can boot 1, 2, 4, or 8 GPU servers, connect to the render farm machine, render in Blender, Cinema 4D (Redshift, Octane), or Houdini, and shut the render farm server down when the job is done. The render farm bills like a rental in the iRender app.

## Quick start

Sign in once in the browser (OAuth 2.1). The client opens the iRender page, you check the app name, and you click **Allow**. The client stores an access token (`irmcp_…`) and refreshes it. That token is not limited by the domain or IP list on an API token.

### Claude Code

```
claude mcp add --transport http irender https://mcp.irendering.net/mcp
```

Then run `/mcp`, choose **irender**, and authenticate. The same JSON is in [`examples/claude-code.mcp.json`](examples/claude-code.mcp.json):

```json
{
  "mcpServers": {
    "irender": {
      "type": "http",
      "url": "https://mcp.irendering.net/mcp"
    }
  }
}
```

### Codex

```
codex mcp add irender --url https://mcp.irendering.net/mcp
codex mcp login irender
```

Or merge [`examples/codex.config.toml`](examples/codex.config.toml) into `~/.codex/config.toml`. Boot takes 3–10 minutes depending on the size of the image (template) and the tool waits until it finishes, so the example sets `tool_timeout_sec` to 600.

### Cursor

Copy [`examples/cursor.mcp.json`](examples/cursor.mcp.json) to `.cursor/mcp.json` in a project, or to `%USERPROFILE%\.cursor\mcp.json` on Windows (`~/.cursor/mcp.json` on macOS and Linux). Reload MCP. The first connection opens the browser to approve access.

```json
{
  "mcpServers": {
    "irender": {
      "url": "https://mcp.irendering.net/mcp"
    }
  }
}
```

### API token

Create a key in the iRender web app, page **API & MCP**, tab **AI apps (MCP)** (one key per AI app). The API token on tab **REST API** works too. Send it as `Authorization: Bearer <token>` or as the header `X-Api-Token`. A client that can only store a URL may use `https://mcp.irendering.net/mcp/<token>`. Keep that URL off git and out of chat logs. The domain and IP list on the token is not applied to MCP calls.

To disconnect an OAuth app: web app, **API & MCP**, tab **AI apps (MCP)**, **Connected AI apps (MCP)**, **Disconnect**.

`GET https://mcp.irendering.net/health` checks the service and needs no token. While MCP is switched off, the other paths return 503.

## How to use the render farm

1. Call `list_images` and read that image's `rules` before you boot, shut down, or attach a plan on the render farm.
2. `get_server_availability` shows whether a package still has a free machine. If it does not, move the image with `change_image_package` while it is OFF.
3. `boot_image`, `shutdown_image`, `restart_image`, and `reset_image` wait until they finish and report progress. Boot takes 3–10 minutes depending on the size of the image (template). If `message` is `STILL_IN_PROGRESS`, call `wait_for_image`.
4. A RUNNING image gets its `.rdp` file from `get_remote_desktop_file`. Windows needs `set_ssh` before `get_ssh`. Ubuntu already has SSH.
5. A package with `startsWithRentalPlan` true in `list_packages` starts with a rental plan: it cannot boot by the hour. Call `set_rental_plan` for at least `minimumPlanHours`, then `boot_image`. When the plan ends the image can keep running by the hour (`continueRunning`); after a shutdown the next boot needs a plan again. (`rentalPlanOnly` is the older name of the same flag.) An hourly session bills at least `minimumSessionCharge`, then by the minute. An image inside a rental plan cannot be shut down before the plan ends.

These actions spend balance or send a request to iRender: `boot_image`, `create_image`, `set_rental_plan`, `extend_rental_plan`, `change_image_package`, `schedule_shutdown`, `update_image_settings`, `set_ssh`, `create_extra_service`.

`shutdown_image`, `restart_image`, and `reset_image` discard unsaved work on the machine.

Prices on the render farm are the rental prices shown in the iRender app for that package. See the [MCP render farm](https://irendering.net/mcp-render-farm/) page.

## Render farm tools

### Images

| Tool | | What it does |
|---|---|---|
| `list_images` | Read | Images on the account, newest first: id, name, status, package, OS, hourly price, rental plan, and rules. No parameters. |
| `get_image` | Read | One image. Parameter: `imageId`. |
| `wait_for_image` | Read | Waits until the image leaves STARTING, PROCESSING, RESTARTING, RESET, or CREATING. `maxWaitSeconds` is 5–55, default 45. Call again if it is still moving. |
| `create_image` | Write | Creates an image on a package. Hourly by default: nothing is charged until boot. A `plan` (`hour`, `3hours`, `6hours`, `day`, `week`, `month`) plus `planUnits` buys a rental plan; the balance is checked now and `planPrice` is charged when the window opens on the first boot. The image is built in the background (`PROCESSING`). Wait until `bootReady` is true. |
| `boot_image` | Write | Starts the rental and charges by the hour, or opens an attached rental plan. Default `waitUntilDone` is true. |
| `shutdown_image` | Write | Shuts a running image down and ends the session. Check `canShutdown` first. A rental plan that is still running returns code 2003. |
| `restart_image` | Write | Restarts the OS of a running image that still responds. |
| `reset_image` | Write | Hard-resets a running image that no longer responds. If it still responds, use `restart_image`. |
| `rename_image` | Write | New name, 1–100 characters. |
| `change_image_package` | Write | Moves an OFF image to another package. The next boot uses the new package and price. |
| `schedule_shutdown` | Write | Shuts a running image down later (`inMinutes`, or `shutdownAt` as ISO 8601 with a timezone), or `cancel`s a pending schedule. From 1 minute to 30 days. Cannot fire before a running rental plan ends. |
| `get_image_settings` | Read | Hardware fixation, internet, drive letters, and whether a rental plan keeps running after it ends. |
| `update_image_settings` | Write | Changes only the fields you pass. Switches are `on` / `off`. Drive letters are one letter, never `C`. Defaults are Z input, Y output, X software, and the three letters must differ. |
| `list_preinstalled` | Read | The pre-installed software a new image of a package can start from (rendering apps, plugins, drivers): id, name, description, software, `noSoftware` (a clean OS), OS version and build. The first item is the default. Parameters: `packageId`, `operatingSystem`. Pass the chosen id to `create_image` as `preInstalledId`. |

`create_image` parameters: `name` (1–100), `packageId` (id or exact name; the package must allow create), `operatingSystem` `windows` (default) or `ubuntu`, empty `plan` for hourly, `planUnits` 1–60, `continueRunning` true to keep billing hourly after the plan, `preInstalledId` from `list_preinstalled` (0 = the package default, no pre-installed software).

### Packages, balance, account

| Tool | | What it does |
|---|---|---|
| `list_packages` | Read | Packages this account may use: GPU count, hourly price, plan prices, `startsWithRentalPlan`, `minimumPlanHours`, `minimumSessionCharge`, rules. |
| `get_server_availability` | Read | Free machines per package right now, split by Windows and Ubuntu. Zero free machines makes boot return code 6. |
| `get_balance` | Read | Main points, bonus points, and the total. |
| `get_user_info` | Read | The signed-in account: login, name, email, level, status, country, timezone, created date, balance, image count, running image count. |
| `get_billing_history` | Read | Rental sessions and what each one cost. `imageId` 0 means every image. `limit` 1–100, default 20. |
| `get_payment_history` | Read | Top-ups, newest first. |
| `get_transaction_history` | Read | Every balance movement: top-up, rental charge, refund, bonus. |
| `get_token_info` | Read | The token in use: owner, created, expiry, declared domains and IPs. |
| `set_rental_plan` | Write | Rents an existing image by plan instead of by the hour. The balance is checked now. `planPrice` is charged and the window opens when the image is RUNNING. An active plan returns `PLAN_ALREADY_ACTIVE`; use `extend_rental_plan`. |
| `extend_rental_plan` | Write | Adds `planUnits` periods to an image that already has a plan (`fixedRental` true). Charged now. The window continues from the current end. An empty `plan` keeps the current period. |

### Connect to the machine

| Tool | | What it does |
|---|---|---|
| `get_ssh` | Read | SSH status (`OFF`, `PENDING`, `INSTALLING`, `READY`, `FAILED`), host, port, username, the `ssh` command when it is usable, and the public key. The password is the image's remote password and is not returned. |
| `set_ssh` | Write | Turns SSH on or off on a Windows image. The first time on a running image installs OpenSSH, which takes a few minutes. You may add one OpenSSH public key. `removeAllKeys` true deletes stored keys. Never send a private key. |
| `map_drives` | Write | Remaps input (usually Z:), output (Y:), and software (X:) on a RUNNING Windows image. An SSH session is a separate login. Code 2 if the image is not running or is Ubuntu. |
| `get_remote_desktop_file` | Read | The `.rdp` file of a RUNNING image: `fileName`, `gateway`, `username`, `gateways`, and `content`. Save `content` as `fileName`. The password is not in the file. Default gateway is `VIETNAM`. |

### Licenses

Windows images that are running, with SSH ready. Ubuntu does not use this group.

| Tool | | What it does |
|---|---|---|
| `activate_license` | Write | Turns on Cinema 4D, Redshift, and/or Octane. Cinema 4D and Redshift share one Maxon license. The license is held until `release_license` or the image shuts down. |
| `release_license` | Write | Releases held licenses. Software that is using a license stops rendering. `force` true releases a leftover hold when the process has already stopped. |
| `get_license_status` | Read | Whether a license is on, who holds it (`app` or `cli`), which license, since when, and the phase. |

### Extra requests

| Tool | | What it does |
|---|---|---|
| `list_extra_services` | Read | Extra-service requests, newest first: type, status (`Pending`, `InProgress`, `Approved`, `Rejected`), image, value, note. |
| `create_extra_service` | Write | Opens a request and leaves it `Pending`. `type` is `image_limit`, `storage_limit`, `open_port`, `nvlink`, `parsec`, `hardware_change`, or `license`. `imageId` is required except for the two limit types. A machine fault is reported in the app, not with this tool. `note` is at most 1000 characters. |

## Render farm safety

Confirm with the account owner before any render farm tool that spends money or discards unsaved work. Booting a render farm server starts paid use. Shutting a render farm server down discards unsaved work on that machine.

- Read tools (`list_images`, `get_image`, `get_balance`, and the other read tools above) do not start a rental.
- `boot_image` starts paid use. Code 4 means the balance is too low. Code 6 means the package has no free machine.
- `shutdown_image`, `restart_image`, `reset_image`, and a scheduled shutdown drop unsaved work on that machine.
- A running rental plan cannot be shut down early (code 2003). When the plan ends, the machine shuts down, or keeps running hourly if `continueRunning` is set.
- The server does not delete an image, change the payment method, or return Remote Desktop and SSH passwords.
- `GET /health` is the only path that needs no token.

## Error codes

| Code | Meaning | What to do |
|---|---|---|
| 1 | Success, or the command was queued and the tool waited until it finished. | Read `data`. |
| 2 | The image is not in the state this command needs. May include `PLAN_ALREADY_ACTIVE` or `NO_RENTAL_PLAN`. | Read `get_image`. Extend a running plan, or attach a plan if it is hourly. |
| 4 | Balance too low. | Top up in the web app or the desktop app. |
| 6 | The package has no free machine. | Try later, or change package while the image is OFF. |
| 9 | Cannot boot yet. Message `CURRENT_STATE_x`. | Read `get_image`. The image may be starting or processing. |
| 2001 | The account is at its image limit. | `create_extra_service` with type `image_limit`. |
| 2002 | `RENTAL_PLAN_REQUIRED`. This package boots only with a rental plan. | `set_rental_plan` for at least `minimumPlanHours`, then boot again. |
| 2003 | `RENTAL_PLAN_RUNNING_CONTACT_SUPPORT`. The plan is running. | Contact iRender support to stop early. |
| 2004 | `RENTAL_PLAN_TOO_SHORT`. Shorter than `minimumPlanHours`. | Pick a longer period or raise `planUnits`. |
| 62004 | Another action on this image is still running. | Wait, then `get_image` or `wait_for_image`. |
| 62001 / 62002 | Token invalid or expired. | Sign in to the `irender` server again. |

Some refusals come back as text in `message`: `STILL_IN_PROGRESS`, `SSH_NOT_READY`, `WINDOWS_ONLY`, `NOT_RUNNING`, `BAD_IMAGE_ID`, `BAD_SWITCH`, `BAD_DRIVE_LETTER`, `LICENSE_CLI_MISSING`, `PLAN_ALREADY_ACTIVE`, `NO_RENTAL_PLAN`, `RENTAL_PLAN_REQUIRED`, `RENTAL_PLAN_RUNNING_CONTACT_SUPPORT`, `RENTAL_PLAN_TOO_SHORT`.

## Files on Z: and Y:

The file bytes do not pass through the MCP call. Each tool answers a `curl` command (or part urls) for a client that can run a shell, such as Claude Code. Do not paste the key or the urls into chat, git, or a log. A folder upload is one call per file, or a zip first. A file already at that path on Z: is replaced.

These five tools are live on the public server. They need a client that can run shell commands, such as Claude Code.

| Tool | | What it does |
|---|---|---|
| `upload_to_z` | Write | How to put one local file on the account's Z: drive (input, mounted by every image). Parameters: `path` (relative to the Z: root, `/` between folders, folders are created), `sizeBytes`. `method` `sftp`: one POST, the file is on Z: at once. `method` `multipart`: PUT each part to its url, keep every `ETag`, then call `complete_z_upload`. The file reaches Z: a few minutes later. |
| `get_z_upload_urls` | Read | More part urls of a multipart upload (the first call returns at most 100), or fresh urls after they expire (30 minutes). Parameters: `staging`, `path`, `uploadId` from `upload_to_z`, `fromPart` (1 is the first part), `count` 1–100 (default 100). |
| `complete_z_upload` | Write | Finishes a multipart upload after every part is sent, then queues the copy onto Z:. Parameters: `staging`, `path`, `uploadId`, and `etags` (the `ETag` of each part, part 1 first). |
| `download_from_y` | Read | How to fetch a file, or the files of a folder, from the account's Y: drive (output). Parameter: `path` relative to the Y: root, for example `renders/frame_0001.png` or `renders`. `method` `sftp`: run `command` for that file. `method` `presigned`: GET each url (urls last 6 hours; a folder answers at most 100 files). `method` `requested` with message `SYNC_REQUESTED`: the files are still only on the machine and a copy is in progress; call again in a few minutes. |
| `get_sync_jobs` | Read | The account's sync jobs, newest first: the copies between iRender's storage and Z: / Y: (the job `complete_z_upload` queued, or the one `download_from_y` requested). `state` `queued` / `running`: still copying; `done`: the file is on Z: or ready on Y:; `failed` / `canceled`: try again. Parameters: `jobId` (0 = the latest jobs), `limit` 1–50 (default 10). |

Refusals for this group, in `message`: `BAD_PATH`, `BAD_SIZE`, `BAD_UPLOAD`, `BAD_ETAGS`, `FILE_TOO_LARGE`, `FILE_TRANSFER_DISABLED`, `FILE_TRANSFER_UNAVAILABLE`, `FILE_TRANSFER_FAILED`. `SYNC_REQUESTED` is a success (`errorCode` 1) that means the Y: copy is not ready yet.

## Links

- MCP render farm: [https://irendering.net/mcp-render-farm/](https://irendering.net/mcp-render-farm/)
- Website: [https://irendering.net](https://irendering.net)
- Privacy policy: [https://irendering.net/privacy-policy/](https://irendering.net/privacy-policy/)
- Endpoint: `https://mcp.irendering.net/mcp`
- Support: [support@irendering.net](mailto:support@irendering.net)
- Security reports: [SECURITY.md](SECURITY.md)

## License

The files in this repository are under the [MIT License](LICENSE). The hosted MCP render farm is a service from VIET NAM IRENDER TECHNOLOGY JOINT STOCK COMPANY.
