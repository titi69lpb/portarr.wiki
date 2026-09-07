# Troubleshooting

## App won't start: "Missing required environment variables: ..."

Exactly what it says — one or more required variables (see **[Configuration Reference](Configuration-Reference)**) aren't set. The error lists every missing one at once, not just the first, so fix them all in one pass rather than restarting repeatedly to discover them one at a time.

## Some features work, others silently fail, but the app starts fine

Almost certainly the **`HOSTNAME=0.0.0.0`** issue — see **[Docker Deployment § The HOSTNAME=0.0.0.0 gotcha](Docker-Deployment#the-hostname00000-gotcha)**. Without it, the app's own internal self-fetches to its own API routes can't connect, since the standalone server only binds to `localhost` inside the container by default.

## Login redirects back to the login page / "not shared on this server"

- Double-check `PLEX_SERVER_NAME` matches your server's name **exactly** (case-sensitive, must match what Plex reports for that server) — this is used to filter the shared-users list, and a mismatch means Portarr never finds your account in the list even though Plex itself shows the share as active.
- Confirm the account actually has a share to that specific server, not just a Plex account in general.
- If it worked before and stopped: a share can be revoked at plex.tv — Portarr re-checks this on every request for non-owner sessions (see **[Architecture § Auth flow](Architecture#auth-flow)**), so a revoked share is enforced quickly, not just at next login.

## Emails aren't sending

- Verify `SMTP_HOST`/`SMTP_PORT`/`SMTP_USER`/`SMTP_PASS` with a standalone SMTP test tool first (e.g. `swaks`, or your provider's own test page) — isolate whether the problem is Portarr's config or the SMTP account itself.
- Gmail/Google Workspace: use an [app password](https://support.google.com/accounts/answer/185833), your account password won't work if 2FA is on (and Google increasingly requires app passwords regardless).
- Port 465 expects implicit TLS; port 587 expects STARTTLS. Using the wrong port/mode combination for your provider is a common mismatch.

## Cron endpoints return 401/403

`NEWSLETTER_CRON_SECRET` in your cron command doesn't match the value configured on the server. Check for trailing whitespace or an out-of-date value copy-pasted somewhere — see **[Cron Jobs](Cron-Jobs)**.

## File browser: 404 on every path, or the "Files" link never appears

`FILES_ROOT_PATH` isn't set, or the app was restarted without it after you added it (env changes require a restart, they're read at request time from `process.env`, not hot-reloaded from a running process's stale environment). Confirm the variable is actually present in the running container: `docker exec <container> env | grep FILES_ROOT_PATH`.

## File browser: 503 "service unavailable" instead of listing files

The configured mount is unreachable or hung — a dead network share, an unmounted volume, etc. This is deliberate: a hung filesystem call is bounded by `FS_TIMEOUT_MS` and surfaces as a 503 rather than hanging the request indefinitely. Check the mount from the host: `docker exec <container> ls <FILES_ROOT_PATH>`.

## Downloads are slow / I want to bypass a tunnel

See **[File Browser and Download Proxy](File-Browser-and-Download-Proxy)** — that's what `portarr-dl-proxy` and `DOWNLOAD_PROXY_URL` are for.

## Storage widget doesn't appear on `/admin`

`STORAGE_VOLUMES` is unset, empty, or contains invalid JSON — any of these cause the whole section to simply not render rather than crash. Validate your JSON (a trailing comma or unescaped quote is the usual culprit) and confirm each `path` is actually mounted and readable inside the container.

## Still stuck?

Open an issue with: what you set (redact secrets), the exact error/behavior, and `docker logs <container>` output around the time of the problem. [github.com/titi69lpb/portarr/issues](https://github.com/titi69lpb/portarr/issues)
