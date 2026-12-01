# Roadmap

Kera is built in vertical slices. The core engine stays decoupled so MCP, CLI, and dashboard
interfaces can reuse the same proxy, capture, SQLite, replay, redaction, and provider modules.

---

## Phase 1 — `kera-mcp` MCP server (complete)

**Delivered:** a local MCP `stdio` server for AI coding agents.

| Milestone | Status | Scope |
| :-------- | :----- | :---- |
| Milestone 0 | ✅ | TypeScript ESM foundation, quality gates, CI, agent rules, skills, design docs |
| Milestone 1 | ✅ | Config validation, `~/.kera` data directory, SQLite migrations, repository, ring-buffer pruning |
| Milestone 2 | ✅ | Local HTTP reverse proxy, loop protection, raw byte/header capture, error/limit handling |
| Milestone 3 | ✅ | Core query services, centralized redaction, context compression |
| Milestone 4 | ✅ | Safe replay engine, destination guard, JSON payload diff |
| Milestone 5 | ✅ | MCP `stdio` server and the five Phase 1 tools |
| Milestone 6 | ✅ | Eight provider labels, signed-replay warnings, debugging skill, release verification |

**Phase 1 success condition:** an MCP-capable coding agent can inspect a real captured webhook,
identify the failure, replay the request after a code fix, and inspect the new result.

**Published release:** `kera-mcp@0.3.0`, with the Phase 1 tool set below.

**Published tool set:** `list_requests`, `inspect_request`, `replay_request`, `diff_payloads`,
`clear_traffic`.

---

## Phase 1.5 — Opt-in tunnels, Claude Code plugin, and MCP listings (complete)

**Delivered:** external webhook delivery without a hosted Kera account, packaged for Claude Code,
and listed in the public MCP directories.

| Item | Status | Details |
| :--- | :----- | :------ |
| Cloudflare Quick Tunnel | ✅ | `--tunnel` flag or `KERA_TUNNEL=true`; off by default |
| Tunnel lifecycle | ✅ | Requires `cloudflared` on `PATH`; loopback-only listener; 30s startup; edge registration; stderr-only logs |
| `get_tunnel_url` | ✅ | Sixth MCP tool; returns active URL or disabled/starting/failed status |
| Claude Code plugin | ✅ | Marketplace install, bundled MCP launcher, webhook debugging skill |
| Plugin launcher | ✅ | Runs `npx -y kera-mcp` |
| Tunnel safety docs | ✅ | Public exposure, route coverage, logs, shutdown, and opt-in rules |
| npm release | ✅ | `kera-mcp@0.3.0` includes tunneling and `get_tunnel_url` |
| Glama listing | ✅ | <https://glama.ai/mcp/servers/mcdavidobioha/kera> |
| Official MCP Registry | ✅ | `io.github.mcdavidobioha/kera` |

### Phase 1.5 behavior

```text
Provider ──HTTPS──▶ Cloudflare Quick Tunnel ──▶ 127.0.0.1:4000 ──▶ Your app
```

- Disabled by default.
- No Cloudflare account required for a Quick Tunnel.
- The URL is random, public, unauthenticated, and changes every session.
- A tunnel failure leaves local capture and the other MCP tools available.
- The proxy remains bound to `127.0.0.1`; tunnel mode rejects other bind hosts.
- MCP stays local on `stdio`; only the HTTP proxy is exposed.

### Version and release note

Phase 1.5 shipped in `kera-mcp@0.3.0`. Both the [Glama listing](https://glama.ai/mcp/servers/mcdavidobioha/kera)
and the Official MCP Registry entry `io.github.mcdavidobioha/kera` resolve to that release.
Call `tools/list` to confirm `get_tunnel_url` is present in your client.

---

## Phase 2 — Standalone `kera` CLI (planned)

Expose the same core engine through a terminal interface:

```bash
kera listen <target-port>
kera requests
kera inspect <request-id>
kera replay <request-id>
kera clear
```

Planned capabilities:

- Live terminal request streaming.
- Terminal UI (TUI) for browsing and inspecting traffic.
- Human-readable and machine-readable JSON output.

Constraints:

- No separate proxy, database, or replay engine.
- Reuse Phase 1 core modules.
- Tunnel support is already delivered in Phase 1.5; the CLI should reuse it rather than inventing
  another tunnel stack.

Status: **not implemented**.

---

## Phase 3 — Companion dashboard and optional relay (planned)

Add:

- A local browser dashboard, initially on a configurable local port, for visual request inspection,
  JSON diffs, and one-click replay.
- An optional hosted relay for persistent public webhook URLs.

Explicit non-goals for Phase 1/1.5:

- Cloud accounts.
- Hosted persistence.
- Multi-user authentication.
- A mandatory external service.
- Telemetry.

Status: **not implemented**.

---

## Status summary

| Capability | Status |
| :--------- | :----- |
| Local HTTP proxy + capture | ✅ Shipped |
| SQLite persistence + ring buffer | ✅ Shipped |
| Redaction + compression | ✅ Shipped |
| Replay + destination guards | ✅ Shipped |
| JSON payload diffs | ✅ Shipped |
| MCP `stdio` server | ✅ Shipped |
| Eight webhook provider labels | ✅ Shipped |
| `clear_traffic` confirmation flow | ✅ Shipped |
| Opt-in Cloudflare Quick Tunnel | ✅ Shipped in `0.3.0` |
| `get_tunnel_url` | ✅ Shipped in `0.3.0` |
| Claude Code plugin | ✅ Shipped in `0.3.0` |
| Glama listing | ✅ Published |
| Official MCP Registry listing | ✅ Published (`io.github.mcdavidobioha/kera`) |
| Standalone `kera` CLI / TUI | 🔜 Phase 2 |
| Local dashboard | 🔜 Phase 3 |
| Optional hosted relay | 🔜 Phase 3 |

---

## Release process

- Semantic Versioning with Changesets.
- `pnpm run check` is the quality gate: lint, formatting, typecheck, tests, build.
- `pnpm changeset` for publishable changes.
- The release workflow runs on GitHub Actions and publishes with npm Trusted Publishing.
- npm publication and public GitHub releases require **explicit project-owner approval**.

See [[Architecture and Contributing]] for commands and PR rules, and
[[Configuration and Flags]] for all implemented options.
