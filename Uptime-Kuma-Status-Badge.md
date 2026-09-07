# Uptime Kuma Status Badge

The dashboard can show a minimal status badge — "all services operational" or "N services down" — backed by [Uptime Kuma](https://github.com/louislam/uptime-kuma), an open-source uptime monitor. This is deliberately minimal by design: no per-monitor detail, no drill-down, just a single at-a-glance signal so users know whether something's wrong before they file a support request about it.

## Enabling it

Both variables are required together — set one without the other and the badge just doesn't render (fails safe, no crash):

```
KUMA_URL=https://kuma.example.com
KUMA_API_KEY=your-kuma-api-key
```

Generate the API key from Uptime Kuma itself: Settings → API Keys → Add API Key. A read-only key is sufficient — Portarr only ever reads monitor status, it never modifies anything in Kuma.

## What it shows

- All monitored services up → a quiet "all operational" indicator.
- One or more down → a count ("N down"), no names, no details. This is intentional — the badge is meant to reassure or flag "something's wrong, check with the admin," not to double as a full status page. If you want a detailed public status page, point users at Uptime Kuma's own status page feature instead.

## Unset

If you don't run Uptime Kuma, or don't want the badge, just leave both variables unset — the dashboard renders identically otherwise, with no gap or placeholder where the badge would be.
