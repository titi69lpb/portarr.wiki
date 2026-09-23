# Configuration Reference

Portarr is configured entirely through environment variables — copy `.env.example` to `.env.local` (dev) or `.env` (Docker) and fill it in.

**Required** variables must all be set or the app refuses to start, printing every missing variable name at once (not just the first one it finds). **Optional** variables can be left unset — the app runs fine, and the feature each one powers simply doesn't appear in the UI. Nothing crashes because an optional variable is missing; this is a deliberate design choice, not an oversight.

## Core (required)

| Variable | Notes |
|---|---|
| `DATABASE_PATH` | Path to the SQLite file, e.g. `./data/portal.db`. Auto-created (schema + migrations) on first connect. |
| `SESSION_SECRET` | Random string, 32+ characters. Signs the session cookie (HS256 JWT). Generate with `openssl rand -hex 32`. |
| `PUBLIC_BASE_URL` | The app's own public URL, e.g. `https://portal.example.com`. Used to build absolute links in outgoing emails. |

## Plex (required)

| Variable | Notes |
|---|---|
| `PLEX_URL` | Your Plex server's URL, e.g. `https://plex.example.com` or `http://192.168.1.10:32400`. |
| `PLEX_SERVER_TOKEN` | See [Installation § Getting your API tokens](Installation#getting-your-api-tokens). |
| `PLEX_SERVER_NAME` | Must exactly match your server's name as it appears in Plex (used to filter the shared-users list to *this* server). |
| `PLEX_CLIENT_IDENTIFIER` | Any fixed UUID, generated once. |

## Tautulli, Sonarr, Radarr, Overseerr (required)

| Variable | Notes |
|---|---|
| `TAUTULLI_URL`, `TAUTULLI_API_KEY` | Plex now-playing, dashboard stats. |
| `SONARR_URL`, `SONARR_API_KEY` | TV release calendar. |
| `RADARR_URL`, `RADARR_API_KEY` | Movie release calendar. |
| `OVERSEERR_URL`, `OVERSEERR_API_KEY` | Pending requests, availability notifications. |

## Jellyfin (optional)

| Variable | Notes |
|---|---|
| `JELLYFIN_URL` | Your Jellyfin server's URL, e.g. `https://jellyfin.example.com`. |
| `JELLYFIN_API_KEY` | Dashboard → API Keys → New API Key. |

Setting both turns on Jellyfin login (username + password, checked live against your server, never stored) alongside Plex. Every enabled Jellyfin account becomes a member; Jellyfin admins become portal owners. Jellyfin has no per-user email, so Portarr looks it up in Overseerr/Seerr's user list (matched by unique username, or by Jellyfin id when Seerr knows it) — with no match, the member is listed but excluded from mailings.

## Jellyfin activity (optional, requires Jellyfin above)

| Variable | Notes |
|---|---|
| `JELLYFIN_ACTIVITY_SOURCE` | `native` (default) or `jellystat`. Chooses how now-playing/stats/history are sourced for Jellyfin members. |
| `JELLYSTAT_URL`, `JELLYSTAT_API_KEY` | Only used when `JELLYFIN_ACTIVITY_SOURCE=jellystat`. Jellystat → Settings → API Keys. |

With `JELLYFIN_ACTIVITY_SOURCE` left at its default (`native`), Jellyfin members get now-playing only, read straight from Jellyfin's own `/Sessions` — no extra service to run. Setting it to `jellystat` and pointing `JELLYSTAT_URL`/`JELLYSTAT_API_KEY` at a running [Jellystat](https://github.com/CyferShepard/Jellystat) instance gives Jellyfin members the same dashboard sections Plex members get from Tautulli: personal stats, watch history, and the "Box Office" global widget (most-watched/popular movies and shows, most active libraries and users).

## SMTP (required)

| Variable | Notes |
|---|---|
| `SMTP_HOST`, `SMTP_PORT` | e.g. `smtp.gmail.com`, `465` (implicit TLS) or `587` (STARTTLS). |
| `SMTP_USER`, `SMTP_PASS` | Credentials. For Gmail/Google Workspace, use an [app password](https://support.google.com/accounts/answer/185833), not your real password. |
| `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME` | The From: header on every outgoing email. |
| `NEWSLETTER_CRON_SECRET` | Shared secret required by the `/api/admin/newsletter/send` and `/api/cron/request-availability` endpoints — see [Cron Jobs](Cron-Jobs). Any long random string. |

## Sidebar shortcuts (optional)

Eight independent link slots — Plex, Overseerr, Tautulli, Jellyfin, Jellystat, Wizarr, Posterr, Plex Rewind. Full details, including why the icon URL is never auto-guessed: **[Sidebar Shortcuts](Sidebar-Shortcuts)**.

```
SHORTCUT_PLEX_URL=https://plex.example.com
SHORTCUT_PLEX_ICON_URL=https://plex.example.com/favicon.ico
```

## File browser & download proxy (optional)

| Variable | Notes |
|---|---|
| `FILES_ROOT_PATH` | Absolute path to the directory to browse. Setting this turns on `/files`, the sidebar "Files" link, and the download route. |
| `FS_TIMEOUT_MS` | Timeout (ms) for filesystem calls against the mount. Default `5000`. Raise this if your storage is a slow network mount. |
| `DOWNLOAD_SIGNING_SECRET` | Only needed alongside `DOWNLOAD_PROXY_URL`. Any long random string, shared with the proxy. |
| `DOWNLOAD_PROXY_URL` | If set, downloads redirect here instead of streaming through the app. See **[File Browser and Download Proxy](File-Browser-and-Download-Proxy)**. |
| `STORAGE_VOLUMES` | JSON array shown as usage bars on `/admin`: `[{"name":"Main Storage","path":"/mnt/shared-storage"}]`. Independent of `FILES_ROOT_PATH` — you can show storage usage without exposing a file browser, or vice versa. |

## Status badge (optional)

| Variable | Notes |
|---|---|
| `KUMA_URL`, `KUMA_API_KEY` | Both required together. Powers an "all up" / "N down" badge on the dashboard, backed by [Uptime Kuma](https://github.com/louislam/uptime-kuma). See **[Uptime Kuma Status Badge](Uptime-Kuma-Status-Badge)**. |

## A note on validation

`loadConfig()` (the single place every variable is read) validates required variables at startup, not lazily on first use — so a misconfigured deploy fails immediately and loudly at boot, with every missing variable named at once, rather than surfacing as a mysterious 500 the first time a user hits some particular page.
