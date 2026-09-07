# Installation

## Requirements

Portarr is a portal — it doesn't replace or manage your media stack, it just talks to services you already run:

| Service | Used for |
|---|---|
| [Plex Media Server](https://www.plex.tv/) | Login, library data, now-playing, search |
| [Tautulli](https://tautulli.com/) | Now-playing details, server-wide and personal stats |
| [Sonarr](https://sonarr.tv/) | TV release calendar |
| [Radarr](https://radarr.video/) | Movie release calendar |
| [Overseerr](https://overseerr.dev/) | Pending requests, availability notifications |
| SMTP account | Mailing, newsletter, availability notification emails |

You need an API token/key for each of Plex, Tautulli, Sonarr, Radarr and Overseerr. This wiki assumes you already have all five running — setting them up is outside Portarr's scope, see each project's own docs.

Runtime: Node.js 20+ for local development, or Docker for everything else. Production deployments should use Docker — see **[Docker Deployment](Docker-Deployment)**.

## Getting your API tokens

- **Plex server token**: sign in to Plex Web, open any item, click the `⋮` menu → *Get Info* → *View XML*, and copy the `X-Plex-Token` value from the resulting URL. (Or see [Plex's own guide](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/).)
- **Plex client identifier**: any fixed UUID you generate once and reuse (e.g. `uuidgen` on Linux/macOS, or any online UUID v4 generator) — it just needs to stay constant across restarts, it doesn't need to mean anything.
- **Tautulli**: Settings → Web Interface → API → API Key.
- **Sonarr / Radarr**: Settings → General → Security → API Key.
- **Overseerr**: Settings → General → API Key.

## Local development

```bash
git clone https://github.com/titi69lpb/portarr.git
cd portarr
cp .env.example .env.local   # fill in real values — see Configuration Reference
npm install
npm run dev
```

The app is now at `http://localhost:3000`. `npm run dev` uses Next.js's dev server (hot reload, unminified errors) — don't use it in production.

## Verifying everything works

```bash
npm test          # vitest run — unit/integration tests
npm run typecheck   # tsc --noEmit
npm run build      # next build — the real correctness check; catches Server/Client Component
                    # boundary mistakes and route handler bugs the other two miss
```

Run `npm run build` before trusting a config or code change — it's the closest thing to what production actually executes.

## Next steps

- Full variable-by-variable reference: **[Configuration Reference](Configuration-Reference)**
- Ready to go to production: **[Docker Deployment](Docker-Deployment)**
