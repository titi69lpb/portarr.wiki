# Architecture

## Stack

- **Next.js 14, App Router, TypeScript** — Server Components for pages that read from upstream APIs or the database directly (no extra network hop through the app's own API), Client Components only where interactivity genuinely requires it (search modal, poster carousel animation, forms).
- **SQLite via `better-sqlite3`** — the only thing Portarr persists itself is: users (synced from Plex), announcements, mail templates + send history, newsletter subscriptions/archive. Everything else (library data, stats, requests) is read live from the upstream services on each request, optionally cached briefly (see below) — Portarr never becomes a second source of truth for your library.
- **Docker, multi-stage build, Next.js standalone output** — the runtime image only contains the built `.next/standalone` output plus `public/`, not the full `node_modules`/source tree.

## Auth flow

1. User clicks "Connect with Plex" → Portarr creates a Plex PIN (`plex.tv/api/v2/pins`) and opens `app.plex.tv/auth` with that PIN's code.
2. User authenticates directly with Plex (Portarr never sees their Plex password).
3. Portarr polls the PIN endpoint until it's claimed, then fetches the authenticated user's Plex identity.
4. Portarr checks whether that Plex account is actually shared on the configured server (`PLEX_SERVER_NAME`) — if not, login is rejected even though Plex-side auth succeeded.
5. A session JWT (HS256, signed with `SESSION_SECRET`) is set as an HTTP-only cookie, valid 30 days.
6. On every request (except owner sessions), middleware re-verifies the user is *still* shared on the server — a share revoked at plex.tv takes effect quickly rather than the old session silently continuing to work for up to 30 days.

## Upstream call caching

A short in-memory TTL cache (default a handful of seconds, see `src/lib/ttl-cache.ts`) sits in front of most upstream calls (Tautulli, Sonarr, Radarr, Overseerr, Kuma) so a dashboard render with many widgets doesn't fire off a dozen redundant upstream requests. One deliberate exception: Plex "now playing" data is **never** cached — that's a real-time state where staleness would be immediately visible and confusing (a user finishing playback should see the dashboard update, not a stale "still watching" for several more seconds).

## Filesystem safety (file browser)

Every path the file browser touches — listing, download — is resolved through `realpath` and checked against the configured root before any filesystem operation runs. This defeats symlink-based escape attempts, not just naive `../` string checks. Filesystem calls (`realpath`, `readdir`, `stat`) are wrapped in a timeout (`FS_TIMEOUT_MS`) so a dead/hung network mount surfaces as a `503` to the user instead of hanging the request — and, since Node is single-threaded for request handling, a hung unbounded call there could otherwise stall unrelated requests too.

## Repository layout (high level)

```
src/
  app/            # Next.js App Router — pages + API routes
  components/     # React components (Server + Client)
  lib/            # Business logic: Plex/Tautulli/Sonarr/Radarr/Overseerr clients,
                   # config loading, session handling, mail, the file browser, etc.
tests/            # vitest — mirrors src/ structure
```

`src/lib/config.ts` is the single place every environment variable is read — see its `AppConfig` interface for the authoritative, always-up-to-date list of every config field and whether it's required.

## Companion service

[`portarr-dl-proxy`](https://github.com/titi69lpb/portarr-dl-proxy) is a separate, optional, minimal HTTP server for the download-proxy use case — see **[File Browser and Download Proxy](File-Browser-and-Download-Proxy)**. It shares no code with the main app; the only coupling is the HMAC signature scheme both sides implement independently.
