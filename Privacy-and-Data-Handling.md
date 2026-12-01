# Privacy and Data Handling

Kera runs on your machine. It requires no Kera account or Kera-hosted service and sends
**0 bytes to Kera infrastructure**. Kera does not collect analytics or telemetry, upload
captures, or sync captures to the cloud.

## What Kera stores locally

Kera stores captured HTTP request and response metadata, including methods, paths, query
strings, headers, status codes, and timing, as well as the original body bytes up to the
configured per-body limit. It can also store provider labels and links between original
captures and replays. The database can contain credentials and personal information;
redaction changes what is displayed, not what is stored.

| Setting | Default |
| --- | --- |
| Data directory | `~/.kera/`, mode `0700` on POSIX |
| Traffic database | `~/.kera/traffic.db`, mode `0600` on POSIX |
| SQLite sidecar files | `0600` on POSIX |
| Retention | The newest **1,000 captures**, including failed requests and replays |
| Capture size | Up to **1 MiB per request body** and **1 MiB per response body** |

Use `KERA_DATA_DIR` or the MCP `--data-dir` flag to select a different store.
`KERA_MAX_STORED_REQUESTS` changes the retention count. See [[Configuration and Flags]] for
limits and defaults.

### Delete captures

- **CLI:** Run `kera clear` and confirm. Use `kera clear --older-than 60` to remove only
  captures older than 60 minutes.
- **MCP:** Call `clear_traffic` without confirmation to preview the scope. Then call it
  with the same scope and `confirm: true`. Omit `older_than_minutes` to select all captures.
- **Remove the local store:** Stop all Kera processes using it. Delete `~/.kera/`, or the
  data directory you configured, to remove the database and any sidecar files. This also
  removes other local Kera files in that directory.

Deleting local captures does not delete backups, exports, editor or model-provider logs,
or copies held by a service that already received the traffic.

## Redaction before inspection

Default inspection masks `Authorization`, `Cookie`, `Set-Cookie`, recognized API key and
token headers, webhook signatures, and sensitive fields such as `password`, `api_key`, and
`secret` in JSON. It also masks recognized values in query strings and URL-encoded forms.

Redaction is name-based. Secrets in paths, unrelated header values, or free-form text may
remain visible. `raw: true` remains redacted unless you start Kera with
`KERA_REDACTION_POLICY=allow-unredacted-raw`. Keep the default policy when sharing traffic
with an AI client. See [[Security and Privacy]] for the masking rules and limits.

## When data leaves your machine

| Feature | What is sent and where |
| --- | --- |
| **MCP and your AI client** | Kera sends tool results to your MCP client over local `stdio` when you or the client invokes a tool. The client may include those results in model context or logs. The client's settings and your model provider's policies govern what happens next. Kera never contacts the model provider directly. |
| **Public Quick Tunnel** | Disabled by default. Enable it with `--tunnel` or MCP `KERA_TUNNEL=true`. Cloudflare terminates public HTTPS, and requests and responses transit Cloudflare between callers and `cloudflared` on your machine. Kera receives requests on `127.0.0.1`. If binary setup is needed, the wrapper may also download the executable from Cloudflare's GitHub releases. |
| **Dashboard icons** | The dashboard serves bundled SVGs from its local listener, without internet access. There are no Logo.dev or external favicon lookups in the current dashboard; `KERA_LOGO_DEV_TOKEN` and `KERA_UI_EXTERNAL_ICONS` are not supported settings. |
| **Configured application target** | Forwarded and replayed requests go to the upstream you configure. If it is remote, that traffic leaves your machine. Redaction applies to inspection output, not to forwarding or replay. |

## Responsible use

- Use synthetic or test data where possible. Do not capture regulated personal data or
  payment-card (PCI) data unless you are authorized to handle it and your environment
  meets the applicable requirements.
- Keep webhook signature verification and application authentication enabled. A Quick
  Tunnel is public and can expose every route reachable through the proxy.
- Review excerpts before sending them to a model provider or pasting them into shared
  logs, issue reports, or chat.

See the [repository security guide](https://github.com/mcdavidobioha/kera/blob/main/docs/SECURITY.md)
for implementation details.
