# File Browser and Download Proxy

Portarr can optionally expose a read-only file browser (e.g. for a software/installers share, not your media library) — the `/files` page, a sidebar "Files" link, and signed, resumable downloads.

## Enabling it

Set `FILES_ROOT_PATH` to an absolute path — this is the root directory users can browse. Nothing outside it is reachable; the app resolves every request through a realpath check and rejects anything that would escape the root (symlink tricks included), returning a 404 rather than exposing the attempt.

```
FILES_ROOT_PATH=/mnt/shared-storage
```

With Docker, mount the corresponding host directory read-only at that path:

```bash
-v /path/on/host:/mnt/shared-storage:ro
```

Unset entirely (the default), the whole feature disappears: no `/files` route, no sidebar link, and the download route always returns 404.

## How downloads work

By default (no `DOWNLOAD_PROXY_URL`), the app streams the file itself, with full HTTP `Range` support — resumable downloads, seeking in a media player, download managers that fetch in chunks all work normally. A malformed or unsatisfiable range returns `416 Range Not Satisfiable` per spec; a satisfiable partial range returns `206` with the correct `Content-Range`/`Content-Length`.

## When you need the download proxy

If your deployment puts Portarr itself behind a slow or tunneled network path to the storage (e.g. Portarr runs on a cloud VM but your files live on a home NAS reachable only through a VPN), streaming through the app means every download crawls at VPN speed even though the storage and the client might otherwise have a fast direct path.

[**portarr-dl-proxy**](https://github.com/titi69lpb/portarr-dl-proxy) solves this: it's a small standalone service you run on a machine that *does* have fast, direct access to the storage. Portarr signs a short-lived URL and redirects the browser straight to the proxy instead of streaming the bytes itself.

### Setting it up

1. Deploy `portarr-dl-proxy` on a machine with direct storage access — see its own [README](https://github.com/titi69lpb/portarr-dl-proxy#readme) for that service's own configuration (`FILES_ROOT_PATH` there must point at the *same* directory content, `PORT`, `FS_TIMEOUT_MS`).
2. Set the same `DOWNLOAD_SIGNING_SECRET` value on **both** services — this is what makes the signature verifiable.
3. On Portarr, set `DOWNLOAD_PROXY_URL` to wherever the proxy is reachable, e.g. `http://192.168.1.50:3000` (it only needs to be reachable by your users' browsers, not necessarily by Portarr itself — Portarr only signs a URL, it never calls the proxy directly).

```
DOWNLOAD_SIGNING_SECRET=a-long-random-value-shared-with-the-proxy
DOWNLOAD_PROXY_URL=http://192.168.1.50:3000
```

Once both are set, every download redirects to the proxy instead of streaming through Portarr. Signed URLs expire after 5 minutes (`HMAC-SHA256` over the path + expiry timestamp) — long enough to start a download, short enough that a leaked link stops working quickly.

### If only one of the two is set

`DOWNLOAD_SIGNING_SECRET` without `DOWNLOAD_PROXY_URL` has no effect — the app still direct-serves, the secret just sits unused (harmless, but pointless: remove it if you're not using a proxy). `DOWNLOAD_PROXY_URL` without `DOWNLOAD_SIGNING_SECRET` also falls back to direct-serving, since a redirect can't be signed without a secret — this is intentional fail-safe behavior rather than a broken/unsigned redirect.

## Storage usage widget

Separate from the file browser: `STORAGE_VOLUMES` shows usage bars on `/admin`, independent of whether `FILES_ROOT_PATH` is set.

```
STORAGE_VOLUMES=[{"name":"Main Storage","path":"/mnt/shared-storage"},{"name":"Backup","path":"/mnt/backup"}]
```

Each `path` must be a real mounted filesystem path visible to the Portarr container (mount it the same way you would `FILES_ROOT_PATH`, even if you don't want a browsable file listing for it — read-only is enough, `statfs` doesn't need write access). An empty or unset `STORAGE_VOLUMES` simply hides the whole "Storage" section on `/admin`.
