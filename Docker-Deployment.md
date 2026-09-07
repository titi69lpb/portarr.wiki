# Docker Deployment

Docker is the recommended way to run Portarr in production.

## Quick start (pre-built image)

A multi-arch image is published to GHCR on every [release](https://github.com/titi69lpb/portarr/releases):

```bash
mkdir -p data
docker run -d \
  --name portarr \
  --env-file .env \
  -e HOSTNAME=0.0.0.0 \
  -v $(pwd)/data:/app/data \
  -p 3000:3000 \
  ghcr.io/titi69lpb/portarr:latest
```

Available tags: `latest` (most recent release), `1` / `1.2` (major / major.minor, auto-updating within that range), `1.2.3` (pinned to an exact release). Pin to an exact version in production if you want deploys to be explicit.

## Building from source instead

```bash
git clone https://github.com/titi69lpb/portarr.git
cd portarr
docker build -t portarr .
docker run -d \
  --name portarr \
  --env-file .env \
  -e HOSTNAME=0.0.0.0 \
  -v $(pwd)/data:/app/data \
  -p 3000:3000 \
  portarr
```

## The `HOSTNAME=0.0.0.0` gotcha

**This is the single most common thing people get wrong.** Next.js's standalone server (what the Docker image runs) binds to `localhost` by default. Inside a container, `localhost` means *the container itself* — so a couple of routes that make an internal HTTP call to the app's own API (self-fetches) will fail to connect, even though the app looks like it's running fine and external requests through your reverse proxy work. Setting `HOSTNAME=0.0.0.0` makes the server bind to all interfaces instead, which fixes it. If you deploy without this and see intermittent failures on specific features rather than a clean startup crash, this is the first thing to check.

## docker-compose

```yaml
services:
  portarr:
    image: ghcr.io/titi69lpb/portarr:latest
    container_name: portarr
    restart: unless-stopped
    env_file:
      - .env
    environment:
      - HOSTNAME=0.0.0.0
    volumes:
      - ./data:/app/data
      # Only if FILES_ROOT_PATH is set — see File Browser and Download Proxy:
      # - /path/on/host:/mnt/shared-storage:ro
    ports:
      - "3000:3000"
```

Put a reverse proxy (Traefik, Caddy, nginx, ...) in front for TLS — the app itself only speaks plain HTTP on port 3000. It doesn't ship its own TLS termination, by design (one job, done well).

## The `data` volume

`/app/data` holds the SQLite database (`DATABASE_PATH` should point inside it, e.g. `./data/portal.db`). Mount it as a persistent volume — without it, every container recreation starts from an empty database (no members, no mail history, no announcements).

## Mounting a file browser directory

If `FILES_ROOT_PATH` is set, mount the corresponding host directory read-only at that same path inside the container:

```bash
-v /path/on/host:/mnt/shared-storage:ro
```

Read-only (`:ro`) is deliberate — the file browser only ever reads and streams, it never needs write access, so don't grant it.

## Updating

```bash
docker pull ghcr.io/titi69lpb/portarr:latest
docker stop portarr && docker rm portarr
docker run -d ... # same command as above
```

With `docker-compose`: `docker compose pull && docker compose up -d`.

## See also

- **[Configuration Reference](Configuration-Reference)** — every environment variable
- **[Troubleshooting](Troubleshooting)** — startup failures, connectivity issues
