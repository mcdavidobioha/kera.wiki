# Local Dashboard

The dashboard lets you watch traffic, inspect redacted requests and responses, replay a capture,
and compare JSON payloads. It shares the same SQLite store as the [[Terminal CLI]] and MCP server.

## Start the dashboard

The `kera-terminal@0.1.0` npm package does not include the dashboard. To try it now, build
from `main` with Node.js 20 or newer and pnpm:

```bash
git clone https://github.com/mcdavidobioha/kera.git
cd kera
pnpm install --frozen-lockfile
pnpm run build
alias kera="node \"$PWD/packages/cli/dist/index.js\""
```

The alias applies to this terminal. See the
[development guide](https://github.com/mcdavidobioha/kera/blob/main/docs/DEVELOPMENT.md#run-kera-from-a-source-checkout)
for more source-build options.

Start your app on port `3000`, then launch the proxy and dashboard together:

```bash
kera listen 3000 --dashboard
```

Send test traffic to **`http://127.0.0.1:4000`** and open **<http://127.0.0.1:4040>** in your
browser. If Kera is already capturing traffic in another process, use standalone mode:

```bash
kera ui                 # View traffic without starting a proxy
kera ui --target 3000   # Also enable replay to the local app
```

Set the same `KERA_DATA_DIR` as the capture process if it uses a custom store. To change the
dashboard port, set `KERA_UI_PORT`, pass `kera ui --port 4140`, or use
`kera listen 3000 --dashboard --ui-port 4140`. The dashboard always binds to `127.0.0.1`.

## Inspect and replay

1. Filter the live request list by status, provider, or path, or use search. Select a capture to
   inspect headers, payload, response, and timing.
2. Turn on **Raw view** for a larger preview. It still redacts recognized credential fields unless
   Kera was started with `KERA_REDACTION_POLICY=allow-unredacted-raw`.
3. Choose **Replay original** to send the saved request once, or **Edit & replay** to replace or
   remove the body or override headers. Replays invoke your app again. Editing a signed webhook
   can invalidate its signature.
4. Choose **Compare original & replay** to view the JSON payload diff. **Compare payloads** also
   accepts two capture IDs.

**Clear traffic** asks for confirmation before deleting captures from the shared store. The UI
stays on loopback even when you enable a tunnel for the proxy.

See the [dashboard API](https://github.com/mcdavidobioha/kera/blob/main/docs/DASHBOARD.md#local-api)
and [dashboard security model](https://github.com/mcdavidobioha/kera/blob/main/docs/SECURITY.md#local-dashboard).
