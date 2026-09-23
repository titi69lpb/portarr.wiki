# Sidebar Shortcuts

The sidebar can show up to eight quick-link shortcuts to related services: Plex, Overseerr, Tautulli, Jellyfin, Jellystat, Wizarr, Posterr, and Plex Rewind. Each one is entirely optional and independent — set the pair of variables for the ones you actually run, skip the rest.

## Setting a shortcut

Each shortcut needs two variables, `SHORTCUT_<NAME>_URL` and `SHORTCUT_<NAME>_ICON_URL`:

```
SHORTCUT_PLEX_URL=https://plex.example.com
SHORTCUT_PLEX_ICON_URL=https://plex.example.com/favicon.ico

SHORTCUT_OVERSEERR_URL=https://overseerr.example.com
SHORTCUT_OVERSEERR_ICON_URL=https://overseerr.example.com/favicon.ico

SHORTCUT_TAUTULLI_URL=https://tautulli.example.com
SHORTCUT_TAUTULLI_ICON_URL=https://tautulli.example.com/favicon.ico

SHORTCUT_JELLYFIN_URL=https://jellyfin.example.com
SHORTCUT_JELLYFIN_ICON_URL=https://jellyfin.example.com/favicon.ico

SHORTCUT_JELLYSTAT_URL=https://jellystat.example.com
SHORTCUT_JELLYSTAT_ICON_URL=https://jellystat.example.com/favicon.ico

SHORTCUT_WIZARR_URL=https://wizarr.example.com
SHORTCUT_WIZARR_ICON_URL=https://wizarr.example.com/favicon.ico

SHORTCUT_POSTERR_URL=https://posterr.example.com
SHORTCUT_POSTERR_ICON_URL=https://posterr.example.com/favicon.ico

SHORTCUT_PLEX_REWIND_URL=https://plex-rewind.example.com
SHORTCUT_PLEX_REWIND_ICON_URL=https://plex-rewind.example.com/favicon.ico
```

## Behavior

- `_URL` absent → that shortcut doesn't appear in the sidebar at all. There's no fixed list of "the six shortcuts" rendered with blanks — the sidebar only ever shows the ones you've configured.
- `_URL` set, `_ICON_URL` absent → the shortcut appears as a text-only link (no icon).
- Both set → icon + text.

## Why the icon isn't guessed automatically

It would be convenient to derive the icon from the domain (`https://service.example.com/favicon.ico`), but that convention isn't reliable across services — some serve their favicon at a completely different path (e.g. `/favicons/favicon.ico`, or a versioned asset path). A wrong guess either shows a broken image or, worse, silently shows nothing with no indication why. Requiring the icon URL explicitly means what you configure is what you get — no guessing, no surprises. If you don't know a service's icon path offhand, open the service in a browser, check its page source or dev tools' Network tab for the favicon request, and use that URL.

## Adding a service not in the list

The eight names (`PLEX`, `OVERSEERR`, `TAUTULLI`, `JELLYFIN`, `JELLYSTAT`, `WIZARR`, `POSTERR`, `PLEX_REWIND`) are fixed in the current version — there's no way to add a custom shortcut via configuration alone. If you need one, it's a small code change in `src/lib/config.ts` (the `SHORTCUT_DEFS` list); `src/components/AppSidebar.tsx` renders whatever the list contains, so it doesn't need touching. Contributions welcome.
