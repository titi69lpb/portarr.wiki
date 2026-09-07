# Portarr Wiki

Portarr is a lightweight, modern portal for your Plex community — the friendly [Organizr](https://organizr.app) replacement. It talks directly to Plex, Sonarr, Radarr, Overseerr and Tautulli, so every user gets a real Plex login and content that reacts to who's actually looking.

This wiki covers everything beyond the [README](https://github.com/titi69lpb/portarr#readme): step-by-step setup, the full configuration reference, deployment recipes, and troubleshooting.

## Getting started

- **[Installation](Installation)** — requirements, local dev setup, quick start
- **[Configuration Reference](Configuration-Reference)** — every environment variable, what it does, required vs optional
- **[Docker Deployment](Docker-Deployment)** — the recommended way to run Portarr in production, including `docker-compose`

## Optional features

- **[Sidebar Shortcuts](Sidebar-Shortcuts)** — adding links to Plex, Overseerr, Tautulli and other services in the sidebar
- **[File Browser and Download Proxy](File-Browser-and-Download-Proxy)** — exposing a read-only file share, and bypassing a slow network path with `portarr-dl-proxy`
- **[Cron Jobs](Cron-Jobs)** — automating the newsletter and availability notifications
- **[Uptime Kuma Status Badge](Uptime-Kuma-Status-Badge)** — showing service health on the dashboard

## Reference

- **[Architecture](Architecture)** — how the pieces fit together, tech stack, data model
- **[Troubleshooting](Troubleshooting)** — fixes for the issues people actually hit
- **[FAQ](FAQ)** — short answers to common questions

## Project links

- [Source code](https://github.com/titi69lpb/portarr)
- [portarr-dl-proxy](https://github.com/titi69lpb/portarr-dl-proxy) (optional companion service)
- [Report an issue](https://github.com/titi69lpb/portarr/issues)
- [Releases](https://github.com/titi69lpb/portarr/releases) — pre-built Docker images published on every tag
