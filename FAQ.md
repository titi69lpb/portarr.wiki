# FAQ

**Does Portarr replace Sonarr/Radarr/Overseerr/Tautulli?**
No. It's a front-end that talks to all of them — you still run and manage each one independently. Portarr just gives your users one page instead of five.

**Do users need their own Plex account?**
Yes — login is real Plex OAuth, not a shared portal password. Access follows whoever your Plex server actually shares with; there's no separate user database to manage manually (beyond an initial "sync from Plex" to pull in the current share list).

**Can I use this without Sonarr/Radarr/Overseerr?**
Not currently — those integrations are part of `REQUIRED_VARS` (see **[Configuration Reference](Configuration-Reference)**), so the app won't start without them configured. If you don't run one of them, the cleanest workaround today is pointing the URL/key at a real (even mostly-idle) instance rather than trying to omit it — making these independently optional would be a reasonable feature request/contribution.

**Is there a setup wizard / can I configure things from the UI instead of environment variables?**
Not yet — all configuration is environment variables, by design, for this initial release. A database-backed admin configuration UI is a natural next step but isn't part of the current version.

**Can I add a custom sidebar shortcut beyond the six built-in slots?**
Not via configuration alone right now — see **[Sidebar Shortcuts § Adding a service not in the list of six](Sidebar-Shortcuts#adding-a-service-not-in-the-list-of-six)**.

**Does the file browser expose my whole filesystem?**
No — only the directory tree under `FILES_ROOT_PATH`, and every request is path-resolved and checked against that root before touching the filesystem (symlink escapes included). If you don't set `FILES_ROOT_PATH`, the feature doesn't exist at all — no route, no listing, nothing to probe.

**What's the difference between `STORAGE_VOLUMES` and `FILES_ROOT_PATH`?**
`FILES_ROOT_PATH` is a browsable, downloadable directory. `STORAGE_VOLUMES` is just usage bars (total/free space) on `/admin` — they're independent; you can set either, both, or neither.

**Why isn't `portarr-dl-proxy` bundled into the main app?**
Its whole point is running on a *different machine* than the main app (one with faster/more direct access to your storage) — bundling it would defeat the purpose. See **[File Browser and Download Proxy](File-Browser-and-Download-Proxy)**.

**Where's the source of truth for what a config field actually does?**
`src/lib/config.ts`'s `AppConfig` interface and its inline comments — the wiki mirrors it, but the code is authoritative if the two ever disagree (open an issue if you spot a mismatch).

**Is there a hosted/SaaS version?**
No — Portarr is self-hosted only, MIT-licensed, run it yourself.
