# Cron Jobs

Two features are cron-triggered rather than running on an internal scheduler — this keeps the app itself simple (no long-running scheduler process to babysit inside the container) and lets you control timing with whatever cron/scheduler your host already has.

Both endpoints reuse `NEWSLETTER_CRON_SECRET` — there's no separate secret to manage.

## Newsletter

Sends the automated "what's new" recap to opted-in users. Trigger it as often as you want new-content recaps to go out — a weekly cadence is typical:

```cron
0 14 * * 5 curl -s -X POST -H "x-newsletter-secret: $NEWSLETTER_CRON_SECRET" https://your-domain.example.com/api/admin/newsletter/send
```

(The example above runs every Friday at 14:00.) You can also trigger a send manually from `/admin/mailings` at any time — the cron job is a convenience, not the only way to send it.

## Availability notifications

Checks for Overseerr requests that are approved but not yet available, and emails the requester once they become available. Run this frequently — it's a lightweight check, capped internally so a single run never sends an unbounded burst of emails:

```cron
*/15 * * * * curl -s -X POST -H "x-cron-secret: $NEWSLETTER_CRON_SECRET" https://your-domain.example.com/api/cron/request-availability
```

## Verifying a cron job is actually working

Both endpoints return a JSON response you can log:

```bash
curl -s -X POST -H "x-newsletter-secret: $NEWSLETTER_CRON_SECRET" https://your-domain.example.com/api/admin/newsletter/send | tee -a /var/log/portarr-newsletter.log
```

A `401`/`403` response means `NEWSLETTER_CRON_SECRET` doesn't match what's configured on the server — double check it's the exact same value in both places (no trailing whitespace from a copy-paste is a common culprit).

## Running cron from inside Docker

If your cron daemon lives on the Docker host (not inside the container, which is the recommended setup — don't add a cron daemon *inside* the app container), the `curl` command just needs network access to wherever Portarr is reachable — usually the same public/internal URL your users use, or a Docker-internal hostname if the cron job runs from another container on the same network.
