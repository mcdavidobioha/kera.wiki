# Terminal CLI

Use `kera` to capture, inspect, and replay traffic from a terminal. The CLI, MCP server, and
[[Local Dashboard]] share `~/.kera/traffic.db`. Set the same `KERA_DATA_DIR` in each process
if you use a different store.

## Install

With Node.js 20 or newer:

```bash
npm install -g kera-terminal
kera --help
```

For a one-off run, or if another npm package already provides `kera`:

```bash
npx --yes --package=kera-terminal -- kera --help
```

`kera-terminal@0.4.0` includes `kera mcp` and the [[Local Dashboard]].
`kera listen 3000` starts the proxy and the dashboard together and opens the dashboard from an
interactive terminal. Pass `--no-dashboard` for a headless run or `--no-open` (or
`KERA_NO_OPEN=true`) to skip the browser tab. Run `kera ui` to inspect existing captures at
<http://127.0.0.1:4040> without a proxy.

## Update Kera

`kera update` is in [PR #35](https://github.com/mcdavidobioha/kera/pull/35) and has not shipped
in `kera-terminal@0.4.0`. Update a global npm install with npm:

```bash
kera --version
npm install -g kera-terminal@latest
```

After upgrading, restart your running CLI and dashboard processes and reconnect any MCP clients
using `kera mcp`.

## Capture and inspect traffic

Start your app on port `3000`, then run:

```bash
kera listen 3000
```

Send requests to `http://127.0.0.1:4000` using the same paths as your app. In another terminal:

```bash
kera requests --limit 10
kera requests --status 5xx --json
kera inspect '<capture-id>'
```

| Command | What it does |
| --- | --- |
| `kera listen <port-or-url>` | Starts the capture proxy and live feed. Use `--port` to change the default capture port `4000`. |
| `kera tui --target 3000` | Watches an existing capture store without starting a listener. The target enables replay from the feed. |
| `kera requests` | Lists recent traffic; filter with `--status`, `--provider`, or `--path`. |
| `kera inspect <id>` | Shows redacted headers, payload previews, status, and timing. `--raw` requests a larger preview under the same startup redaction policy. |
| `kera replay <id> --target 3000` | Sends a saved request once. Use `--body @fixture.json` or `--header 'Name: value'` to override it. |
| `kera clear --older-than 60` | Prompts before deleting captures older than 60 minutes. Omitting the age selects all captures. |
| `kera ui` | Opens the [[Local Dashboard]] listener. |
| `kera mcp --target http://127.0.0.1:3000` | Starts the MCP server over `stdio`. See [[Quickstart and MCP Setup]]. |
| `kera status` | Lists running Kera instances with their PIDs, proxy, dashboard, and tunnel URLs, and uptime. Add `--json` for structured output. |
| `kera stop` | Gracefully stops the only running instance. Use `--port`, `--pid`, or `--all` to select a scope. |
| `kera restart` | Restarts running `kera listen` and `kera ui` instances in the background with their saved settings. Use `--port`, `--pid`, or `--all`. |

`listen --json` and `tui --json` stream one summary per line. `requests --json` emits a single
array. In the interactive feed, press `r` then `y` to confirm replay of the last failed capture,
`c` to clear the screen, or `q` to quit. Replaying runs the upstream handler again; edited signed
webhooks are not re-signed.

## Manage running instances

`kera-terminal@0.4.0` includes `status` and `stop`.

```bash
kera status
kera stop --port 4000
kera stop --all
kera restart --all
```

These commands find instances in the current `KERA_DATA_DIR`. A port can identify either
the proxy or the dashboard. `stop` waits up to three seconds for graceful shutdown; it
does not force-kill processes or delete captures. The MCP equivalents are `get_status` and
`stop_server`; a stop tool call previews by default and requires `confirm: true` to act.

See the [full CLI reference](https://github.com/mcdavidobioha/kera/blob/main/docs/CLI.md)
and [[Configuration and Flags]].
