# Kera

**Your local webhook and network antenna for AI coding agents.**

[![Glama MCP Server](https://glama.ai/mcp/servers/mcdavidobioha/kera/badge)](https://glama.ai/mcp/servers/mcdavidobioha/kera)

Kera is a local-first HTTP reverse proxy, webhook receiver, request-capture store, and replay
engine. It sits between external services and your development server so you and your AI coding
agent can inspect real HTTP traffic, understand failures, replay requests, and verify fixes
without leaving the editor.

```text
External Webhook / HTTP Client
              │
              ▼
   Kera Listener (127.0.0.1:4000) ──────▶ Your Local App (target, e.g. 127.0.0.1:3000)
              │
              ▼
   Local SQLite Store (~/.kera/traffic.db)
              │
              ▼
   AI Coding Agent over MCP stdio
   (list, inspect, replay, diff, clear, get tunnel URL)
```

Optional external delivery:

```text
Provider ──HTTPS──▶ Cloudflare Quick Tunnel ──▶ 127.0.0.1:4000 ──▶ Your app
                    (only with --tunnel)
```

No hosted account, cloud dependency, or telemetry is required. The tunnel is off by default and
uses an accountless Cloudflare Quick Tunnel when explicitly enabled.

---

## Why Kera?

When you build webhook handlers (Stripe, GitHub, Clerk, Shopify, Paystack, and others) with AI
coding assistants such as Claude Code, Cursor, or Windsurf, the debugging loop usually breaks:

1. An external webhook or test request reaches your app and fails with a `500`.
2. Your agent cannot see the incoming headers, raw payload, or exact response.
3. You re-trigger events manually or paste huge `curl` commands to test a fix.

Kera closes that loop locally:

- It **forwards** any HTTP request to your configured local app.
- It **captures** the original request and response bytes in SQLite.
- It **redacts** credentials and signatures before showing data to an agent.
- It gives your agent **MCP tools** to list, inspect, compare, replay, and clear captures.
- It **replays** saved requests against the same target so you can verify a code fix.
- It can start an **opt-in public Quick Tunnel** so a provider can reach your local listener.

---

## Core value proposition

| Problem | Kera's answer |
| :------ | :------------ |
| Your agent cannot see the failed webhook | Captured headers, bodies, status, timing, and proxy errors are exposed over MCP. |
| Secrets leak into agent context | Centralized, name-based redaction runs before compression and before MCP output. |
| Re-triggering events is slow | Replay the exact captured request once, with optional body/header overrides. |
| Comparing payloads is manual | `diff_payloads` returns JSON Pointer paths for added, removed, and changed values. |
| Local storage grows forever | A configurable ring buffer keeps the newest `1000` captures by default. |
| Replay can become an SSRF primitive | Replay is restricted to the configured target with DNS pinning, redirect checks, and loop guards. |
| Localhost cannot receive real webhooks | `--tunnel` starts an opt-in Cloudflare Quick Tunnel and `get_tunnel_url` returns its public URL. |
| MCP protocol corruption | `stdout` is reserved exclusively for JSON-RPC; all diagnostics go to `stderr`. |

---

## Current status

| Item | Status |
| :--- | :----- |
| Package | `kera-mcp@0.3.0` (npm) |
| Phase 1 | **Complete** (Milestones 0–6) |
| Phase 1.5 / Milestone 7 | **Complete and shipped**: Quick Tunnel, `get_tunnel_url`, Claude Code plugin |
| MCP tools | **6**: `list_requests`, `inspect_request`, `replay_request`, `diff_payloads`, `clear_traffic`, `get_tunnel_url` |
| Tunnel | Off by default; requires `cloudflared` on `PATH` and `--tunnel` / `KERA_TUNNEL=true` |
| Listings | [Glama](https://glama.ai/mcp/servers/mcdavidobioha/kera) and Official MCP Registry `io.github.mcdavidobioha/kera` |
| Interfaces | MCP `stdio` server (shipped); plugin packaging included |
| Node.js | `>=20` required; Node 22 recommended |
| License | MIT |
| Telemetry | None |
| Hosted service | None required |

> **Release verification:** npm publishes `kera-mcp@0.3.0`, which includes tunneling and
> `get_tunnel_url`. Call `tools/list` to confirm the tool is present in your client. See [[Roadmap]].

---

## Quick start (30 seconds)

Start your app (for example on `http://127.0.0.1:3000`), then register Kera with your MCP client.

**Claude Code plugin (Milestone 7, Claude Code v2.1.275+):**

```text
/plugin install kera --marketplace mcdavidobioha/kera
```

**Claude Code via `claude mcp add`:**

```bash
claude mcp add --transport stdio kera -- \
  npx -y kera-mcp --target http://127.0.0.1:3000
```

**From a Milestone 7 checkout:**

```bash
pnpm install --frozen-lockfile
pnpm run build
claude mcp add --transport stdio kera -- \
  node /absolute/path/to/kera/dist/index.js --target http://127.0.0.1:3000 --tunnel
```

Then send traffic to **`http://127.0.0.1:4000`** instead of port `3000`. Ask your agent:

> "List the last failed Stripe webhook, inspect it, and tell me why it returned 500."

Full client setup: [[Quickstart and MCP Setup]].

---

## Wiki guide

| Page | What it covers |
| :--- | :------------- |
| [[Quickstart and MCP Setup]] | Claude Code plugin, `claude mcp add`, Cursor, Windsurf, Claude Desktop, Cline, and tunnels. |
| [[MCP Tools Reference]] | All six tools, exact input schemas, defaults, output shapes, errors, and prompt examples. |
| [[Configuration and Flags]] | All CLI flags, `KERA_*` variables, defaults, limits, tunnel constraints, and POSIX permissions. |
| [[Webhook Providers and Plugins]] | Universal capture, built-in provider labels, the `WebhookProvider` interface, and adding providers. |
| [[Security and Privacy]] | Redaction, SSRF/DNS-rebinding defenses, loop prevention, tunnel exposure, and `stdio` isolation. |
| [[Architecture and Contributing]] | Core/adapter boundaries, tunnel lifecycle, SQLite schema, `pnpm` commands, tests, and PR rules. |
| [[Roadmap]] | Phase 1, Milestone 7 / Phase 1.5, Phase 2, and Phase 3 status. |

---

## Project links

- Repository: <https://github.com/mcdavidobioha/kera>
- npm: <https://www.npmjs.com/package/kera-mcp>
- Glama: <https://glama.ai/mcp/servers/mcdavidobioha/kera>
- Official MCP Registry: `io.github.mcdavidobioha/kera`
- Issues: <https://github.com/mcdavidobioha/kera/issues>
- Releases: <https://github.com/mcdavidobioha/kera/releases>
- Security policy: [SECURITY.md](https://github.com/mcdavidobioha/kera/blob/main/SECURITY.md)
- Contributing: [CONTRIBUTING.md](https://github.com/mcdavidobioha/kera/blob/main/CONTRIBUTING.md)

Kera is released under the [MIT License](https://github.com/mcdavidobioha/kera/blob/main/LICENSE).
