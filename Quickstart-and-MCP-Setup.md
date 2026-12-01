# Quickstart and MCP Setup

Kera runs as a **local MCP `stdio` process**. Your MCP client launches Kera, Kera opens an HTTP
listener on `127.0.0.1:4000`, and every request sent to that listener is forwarded to your app and
captured.

Milestone 7 adds an **opt-in Cloudflare Quick Tunnel** for external webhook delivery. Tunneling is
off by default and requires `cloudflared` on the MCP client's `PATH`.

---

## Prerequisites

- **Node.js 20 or newer** (Node 22 recommended; CI tests Node 20 and 22).
- **pnpm 10** if building from a checkout. The exact version is pinned in `package.json`.
- Your local application running on a known URL, for example `http://127.0.0.1:3000`.
- An MCP-capable client: Claude Code, Cursor, Windsurf, Claude Desktop, or Cline.
- For tunneling only: [`cloudflared`](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/downloads/)
  installed and visible on the MCP client's `PATH`.

### Option A — use the npm release (no checkout)

```bash
npx -y kera-mcp --target http://127.0.0.1:3000
```

> `kera-mcp@0.3.0` and later on npm include `get_tunnel_url` and `--tunnel`. Call `tools/list` to
> confirm the tool is present in your client.

### Option B — build from a checkout

```bash
git clone https://github.com/mcdavidobioha/kera.git
cd kera
git switch main
pnpm install --frozen-lockfile
pnpm run build
```

The entrypoint is `dist/index.js`. Replace `/absolute/path/to/kera` in the examples below with your
checkout path.

> Kera must be started **once per capture port**. Do not configure two Kera instances with the same
> `--port`.

---

## Directory & Registry Listings

Kera is published in the public MCP directories. Each listing installs the same released
`kera-mcp` package:

| Listing | Where | Notes |
| :------ | :---- | :---- |
| Glama | <https://glama.ai/mcp/servers/mcdavidobioha/kera> | Hosted listing with tool schemas, online inspector, and badge |
| Official MCP Registry | `io.github.mcdavidobioha/kera` | Registry entry declared in [`server.json`](https://github.com/mcdavidobioha/kera/blob/main/server.json) |
| npm | <https://www.npmjs.com/package/kera-mcp> | Package installed by both listings |

---

## Claude Code

### Plugin install (`kera-mcp@0.3.0`+)

On Claude Code **v2.1.275 or later**:

```text
/plugin install kera --marketplace mcdavidobioha/kera
```

The plugin bundles the MCP server definition and the webhook debugging skill.

- Use `/mcp` to check the connection.
- Use `/kera:webhook-debugging` to load the debugging skill.
- The plugin runs `npx -y kera-mcp`.
- Default target: `http://localhost:3000`. Set `KERA_TARGET_URL` in the environment that launches
  Claude Code to change it.
- Tunnel default: `KERA_TUNNEL=false`. Set `KERA_TUNNEL=true` before starting Claude Code to
  enable the Quick Tunnel.

### Recommended: `claude mcp add`

```bash
claude mcp add --transport stdio kera -- \
  node /absolute/path/to/kera/dist/index.js --target http://127.0.0.1:3000
```

Or with the npm release:

```bash
claude mcp add --transport stdio kera -- \
  npx -y kera-mcp --target http://127.0.0.1:3000
```

With the tunnel:

```bash
claude mcp add --transport stdio kera -- \
  node /absolute/path/to/kera/dist/index.js \
  --target http://127.0.0.1:3000 \
  --tunnel
```

Use `/mcp` inside Claude Code to confirm the server is connected.

### Project `.mcp.json`

```json
{
  "mcpServers": {
    "kera": {
      "type": "stdio",
      "command": "node",
      "args": [
        "/absolute/path/to/kera/dist/index.js",
        "--target",
        "http://127.0.0.1:3000"
      ]
    }
  }
}
```

---

## Cursor

Add the entry to `.cursor/mcp.json` for the project or `~/.cursor/mcp.json` for your user.

```json
{
  "mcpServers": {
    "kera": {
      "type": "stdio",
      "command": "node",
      "args": ["/absolute/path/to/kera/dist/index.js"],
      "env": {
        "KERA_TARGET_URL": "http://127.0.0.1:3000",
        "KERA_LISTEN_PORT": "4000",
        "KERA_TUNNEL": "false"
      }
    }
  }
}
```

Use `args` flags instead of `env` if you prefer:

```json
{
  "mcpServers": {
    "kera": {
      "type": "stdio",
      "command": "node",
      "args": [
        "/absolute/path/to/kera/dist/index.js",
        "--target",
        "http://127.0.0.1:3000"
      ]
    }
  }
}
```

Set `KERA_TUNNEL` to `"true"` to enable the tunnel. `KERA_TUNNEL` accepts only `true` or `false`.

---

## Windsurf

In Cascade's MCP menu, choose **Open MCP config file** and add the entry to
`mcp_config.json`. Refresh the MCP server list afterward.

```json
{
  "mcpServers": {
    "kera": {
      "command": "node",
      "args": [
        "/absolute/path/to/kera/dist/index.js",
        "--target",
        "http://127.0.0.1:3000"
      ]
    }
  }
}
```

---

## Claude Desktop

Edit `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "kera": {
      "command": "node",
      "args": [
        "/absolute/path/to/kera/dist/index.js",
        "--target",
        "http://127.0.0.1:3000"
      ]
    }
  }
}
```

Restart Claude Desktop after saving.

---

## Cline

Open **MCP Servers → Configure → Configure MCP Servers** and add the entry to
`cline_mcp_settings.json`.

```json
{
  "mcpServers": {
    "kera": {
      "command": "node",
      "args": [
        "/absolute/path/to/kera/dist/index.js",
        "--target",
        "http://127.0.0.1:3000"
      ],
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

`autoApprove` is intentionally empty. Replay and clear operations can have real side effects and
should require approval.

---

## Receive external webhooks with `--tunnel`

### 1. Install `cloudflared`

Install the Cloudflare Tunnel client and ensure the **MCP client process** can find it on `PATH`.
Kera launches `cloudflared` itself and does not use a Cloudflare account for a Quick Tunnel.

### 2. Enable tunnel mode

Add `--tunnel` to Kera's arguments:

```bash
node /absolute/path/to/kera/dist/index.js \
  --target http://127.0.0.1:3000 \
  --tunnel
```

Or set the environment variable in the MCP client config:

```json
{
  "mcpServers": {
    "kera": {
      "command": "node",
      "args": ["/absolute/path/to/kera/dist/index.js"],
      "env": {
        "KERA_TARGET_URL": "http://127.0.0.1:3000",
        "KERA_TUNNEL": "true"
      }
    }
  }
}
```

Tunnel mode requires the listener to stay on the literal address **`127.0.0.1`**. Kera rejects
`--host localhost`, `::1`, `0.0.0.0`, or any other interface when `--tunnel` is enabled.

### 3. Ask the agent for the URL

```text
Call get_tunnel_url and give me the public URL.
```

When active, the tool returns:

```json
{
  "ok": true,
  "enabled": true,
  "url": "https://random-words.trycloudflare.com",
  "provider": "cloudflared",
  "targetUrl": "http://127.0.0.1:3000"
}
```

Append your webhook path, for example:

```text
https://random-words.trycloudflare.com/webhooks/stripe
```

### 4. Understand the lifecycle

- Startup can take up to **30 seconds**. `get_tunnel_url` returns `enabled: false` with a
  "starting" message until the URL is assigned and the first edge connection is registered.
- The public URL is **random and changes every session**.
- If `cloudflared` is missing or offline, local capture and all other MCP tools keep working.
  `get_tunnel_url` reports the failure with a safe, actionable message.
- On shutdown, Kera sends `SIGTERM`, waits 2 seconds, then uses `SIGKILL` if needed.
- The tunnel is public and unauthenticated. Read [[Security and Privacy]] before enabling it.

---

## How traffic reaches your agent

```text
External Webhook  ──▶  Tunnel  ──▶  127.0.0.1:4000  ──▶  Local App & SQLite  ──▶  stdio MCP  ──▶  Agent
                        optional,
                        --tunnel
```

Expanded view:

```text
┌──────────────────┐
│ External webhook │
└────────┬─────────┘
         │  HTTPS
         ▼
┌──────────────────────────────────┐
│ Cloudflare Quick Tunnel          │  ← only with --tunnel
│ https://…trycloudflare.com       │
└────────┬─────────────────────────┘
         │  forwards to loopback
         ▼
┌──────────────────────────────────┐
│ Kera listener                    │
│ 127.0.0.1:4000                   │
└──────┬─────────────────┬─────────┘
       │ forward         │ capture
       ▼                 ▼
┌──────────────┐  ┌─────────────────────────┐
│ Local App    │  │ ~/.kera/traffic.db      │
│ :3000        │  │ raw bytes + metadata    │
└──────────────┘  └───────────┬─────────────┘
                              │
                              ▼
                  ┌─────────────────────────┐
                  │ Kera MCP server (stdio) │
                  │ kera / kera-mcp         │
                  └───────────┬─────────────┘
                              │ JSON-RPC
                              ▼
                  ┌─────────────────────────┐
                  │ AI coding agent         │
                  └─────────────────────────┘
```

Steps:

1. A provider sends an HTTPS request to the Quick Tunnel URL (or a local client sends directly to
   `127.0.0.1:4000`).
2. The tunnel forwards the request to Kera's loopback listener.
3. Kera forwards it to the configured target (for example `127.0.0.1:3000`).
4. Kera stores the request and response, preserving raw request bytes and multi-value headers.
5. The agent calls MCP tools over `stdin`/`stdout`; Kera returns redacted, bounded results.
6. After a code fix, the agent calls `replay_request` to send the saved request again.

---

## Verify the connection

1. Start your app.
2. Start or reconnect the MCP client.
3. Send a request to `http://127.0.0.1:4000`, **not** directly to your app.
4. Ask the agent to call `list_requests`.
5. Pass a returned `id` to `inspect_request`.
6. If tunneling is enabled, call `get_tunnel_url` and send a request to the returned URL.

Example prompt:

> "Call `list_requests` with `{"limit": 5}` and tell me what Kera captured."

Expected result: a list containing the request's method, path, status, provider label, and timing.

---

## Troubleshooting

| Symptom | Cause / fix |
| :------ | :---------- |
| `EADDRINUSE` on startup | Another process owns the port. Stop it or choose another `--port`. |
| `Kera's target points to its own listener` | `--target` resolves to Kera's own host/port. Change the target or listen port. |
| Tunnel says `cloudflared was not found` | Install `cloudflared` and put it on the **MCP client's** `PATH`, then restart Kera. |
| Tunnel says it is starting | Wait and call `get_tunnel_url` again; startup allows up to 30 seconds. |
| Tunnel failed / offline | Local capture still works. Check internet access and Cloudflare connectivity, then restart. |
| Tunnel rejected `listenHost` | Use the literal `127.0.0.1`; other bind addresses are not allowed with tunneling. |
| No captures appear | Traffic was sent to your app's port instead of Kera's `4000`, or the client never started Kera. |
| MCP client cannot connect | Check the client's MCP logs. Startup diagnostics go to `stderr`, never `stdout`. |
| Permission error for `~/.kera` | The data directory must be private (`0700` on POSIX). Fix permissions or use `--data-dir`. |
| Agent sees `[REDACTED]` | Expected. Redaction is on by default. See [[Security and Privacy]]. |

More configuration detail: [[Configuration and Flags]]. Exact tool contracts:
[[MCP Tools Reference]].
