# Local Dashboard

The dashboard lets you watch traffic, inspect redacted requests and responses, replay a capture,
and compare JSON payloads. It shares the same SQLite store as the [[Terminal CLI]] and MCP server.

## Start the dashboard

Install `kera-terminal` with Node.js 20 or newer:

```bash
npm install -g kera-terminal
```

`kera-terminal@0.4.0` bundles the dashboard server and browser assets.

Start your app on port `3000`. `kera listen` launches the proxy and the dashboard together:

```bash
kera listen 3000
```

Send test traffic to **`http://127.0.0.1:4000`**. The dashboard is at
**<http://127.0.0.1:4040>** and opens in your browser when you start Kera from an interactive
terminal. Use `--no-open` (or `KERA_NO_OPEN=true`) to skip the browser tab, and `--no-dashboard`
for a headless run; `--dashboard` is still accepted. CI, pipes and `kera restart` never open a
tab. If port `4040` is already in use, Kera prints a warning and keeps the proxy running. If Kera is already capturing traffic in another process, use standalone mode:

```bash
kera ui                 # View traffic without starting a proxy
kera ui --target 3000   # Also enable replay to the local app
```

Set the same `KERA_DATA_DIR` as the capture process if it uses a custom store. To change the
dashboard port, set `KERA_UI_PORT`, pass `kera ui --port 4140`, or use
`kera listen 3000 --ui-port 4140` (an explicit port must be free). The dashboard always binds to `127.0.0.1`.

## Control the live feed

- Switch among **Light**, **Dark**, and **System** in the toolbar. Your preference is saved in the browser.
- Select **All**, **2xx**, **4xx**, **5xx**, or **Replays** and choose a provider to narrow the list.
  Provider marks appear in both the list and inspector.
- Search by path, ID, provider, or redacted request body text. **Pause** holds the list and shows
  how many captures or replays are queued. Turn **Auto-scroll** off to keep your place while live.
- To find an active tunnel started by `kera listen --tunnel`, run `kera status`.
  In `kera-terminal@0.4.0`, the dashboard header may omit the URL for a tunnel started by the
  same `listen` process.

| Shortcut | Action |
| --- | --- |
| `/`, `⌘K`, or `Ctrl+K` | Focus search |
| `j` / `↓`, `k` / `↑` | Navigate requests |
| `r` | Replay the selected request |
| `c` | Copy a redacted curl command |
| `Esc` | Close the open editor, comparison, or inspector |

## Inspect and replay

1. Filter the live request list by status, provider, or path, or use search. Select a capture to
   inspect headers, payload, response, and timing. Use **Copy headers** or **Copy payload** in the
   corresponding tab, or **Copy as curl** for an always-redacted shell command.
2. Turn on **Raw view** for a larger preview. It still redacts recognized credential fields unless
   Kera was started with `KERA_REDACTION_POLICY=allow-unredacted-raw`.
3. Choose **Replay original** to send the saved request once, or **Edit & replay** to replace or
   remove the body or override headers. Replays invoke your app again. Editing a signed webhook
   can invalidate its signature.
4. Choose **Compare original & replay** to view the JSON payload diff. **Compare payloads** also
   accepts two capture IDs. Switch between **Side by side** and **Inline**.

5. Choose **Ask your agent** for a ready prompt to paste into your coding agent. Tick **Flag this
   request for my agent** to mark the capture: MCP `list_requests` lists flagged captures first
   and reports `flagged: true`. Deleting a capture also deletes its flag. This release upgrades the
   shared database, so update `kera-mcp` and `kera-terminal` together.

The **Session** panel (server icon) lists the Kera processes running on this data directory
(proxy, MCP server, dashboards) with a **Stop** button each, the local proxy address, and how many
requests are flagged for your agent. Stop asks first; stopping the MCP server removes your
editor's Kera tools until it restarts the server, and stopping the process that serves the page
ends the dashboard. It uses the same control channel as `kera stop`.

The **Public URL** switch at the end of the address pill starts and stops the Cloudflare tunnel
for a running `kera listen`, without restarting it. Turning it on asks first, because anyone with
the link can then call every route of your app. While it is on, a warning bar under the header
shows the URL with a **Turn off** button. A standalone `kera ui` can control the tunnel only when
exactly one `kera listen` is running. The first-run screen has a **Turn on public URL** button too.
`kera restart` keeps the tunnel as it is running at that moment, so a public URL turned on or off
from the dashboard survives a restart.

**Clear traffic** asks for confirmation before deleting captures from the shared store. The UI
stays on loopback even when you enable a tunnel for the proxy.

See the [dashboard API](https://github.com/mcdavidobioha/kera/blob/main/docs/DASHBOARD.md#local-api)
and [dashboard security model](https://github.com/mcdavidobioha/kera/blob/main/docs/SECURITY.md#local-dashboard).
