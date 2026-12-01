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

The current npm release provides the terminal commands. To use `kera ui`, `kera listen --dashboard`,
or `kera mcp`, use the current source build if those commands are absent from `kera --help`.
See [Run Kera from a source checkout](https://github.com/mcdavidobioha/kera/blob/main/docs/DEVELOPMENT.md#run-kera-from-a-source-checkout).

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

`listen --json` and `tui --json` stream one summary per line. `requests --json` emits a single
array. In the interactive feed, press `r` then `y` to confirm replay of the last failed capture,
`c` to clear the screen, or `q` to quit. Replaying runs the upstream handler again; edited signed
webhooks are not re-signed.

See the [full CLI reference](https://github.com/mcdavidobioha/kera/blob/main/docs/CLI.md)
and [[Configuration and Flags]].
