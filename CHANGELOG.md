# Changelog

All notable changes to videodock-compose. Dates use the format YYYY-MM-DD.

Version numbers track the sibling app repo in lockstep. Entries here cover deployment / `compose.yaml` / README changes; when an app
release does not touch the deployment preset, the version still bumps to stay aligned but
there is no separate entry.

## [2.21.0] — 2026-12-07

### Changed

- **Synced to app v2.21.0** — transcodes are now capped: at most two ffmpeg remux streams run at once (`VD_REMUX_CONCURRENCY`, default 2) and further requests get a fast `503` instead of queueing behind a multi-minute transcode, so a few transcodes can no longer starve ordinary playback or pin the NAS. The login cookie is marked `Secure` when the request arrives over HTTPS — directly or via `X-Forwarded-Proto: https`, with `VD_COOKIE_SECURE=1/0` to force it — while plain HTTP on the LAN keeps working. The UI gained a manual refresh button in the top bar and an offline banner that re-fetches automatically once the network returns. Both new environment variables are optional; `compose.yaml` needs no change.

## [2.20.0] — 2026-12-07

### Changed

- **Log rotation and a memory cap in `compose.yaml`** — Docker's default `json-file` driver never rotates, so `docker logs` could eventually fill Unraid's small `/boot` flash drive. Logs are now capped at 50 MB × 3 files, and the container is limited to 6 GB of memory (with a 512 MB reservation), leaving enough headroom for a 1080p ffmpeg transcode while protecting the rest of the NAS.

- **Synced to app v2.20.0** — a security and performance pass: the Emby proxy now validates item ids and path components, state-changing requests get a same-origin check, signed tokens are scrubbed from logs, and subscription errors can no longer inject HTML. The library gained server-side search, an unauthenticated `/healthz` probe wired into a Docker `HEALTHCHECK`, and a `:rollback` image plus `--rollback` mode for deploys. Task writes are asynchronous, directory scans are cached, hls.js loads on demand, and media streams use a dedicated thread pool. CI now builds the image and smoke-tests the container.

## [2.19.0] — 2026-12-06

### Changed

- **Synced to app v2.19.0** — on a phone, the first tap on a censored cover now reveals it instead of starting the video: the blur clears right where the card sits, a "tap again to play" pill and a small "re-censor" button appear, and only a second tap starts playback. Tapping elsewhere re-censors the cover, so never more than one is exposed at a time; the desktop is unchanged. The UI self-check also no longer reports success after it has crashed. `compose.yaml` needs no change.

## [2.18.0] — 2026-12-06

### Changed

- **Synced to app v2.18.0** — a UI overhaul: the phone first screen now shows videos (the download box collapses to one line, the failure history starts collapsed, the site chips scroll in one row and the logo moved into the top bar), the whole interface now uses one design language (sidebar navigation is no longer a stack of blocks, the login page uses the app's own tokens and supports the light theme), the settings page lines up, the pagination offers clickable page numbers, download failures report a short Chinese reason instead of raw yt-dlp errors, and a missing theme toggle in the top bar is back. `compose.yaml` needs no change.

## [2.17.4] — 2026-12-06

### Changed

- **Synced to app v2.17.4** — settings-page security hardening: the settings API no longer returns the login password in the clear, changing it requires the current one, empty passwords are rejected instead of silently falling back to the default, repeated failed logins are rate limited, and masked secrets can no longer overwrite the real ones. Plus phone usability fixes (44px password fields, dropdowns no longer pushing buttons to the next line) and light-theme readability. `compose.yaml` needs no change.

## [2.17.3] — 2026-12-05

### Changed

- **Synced to app v2.17.3** — the shell scripts are now checked with `shellcheck` in CI (fixing four warnings in `deploy-test.sh`, one of which was a missing `cd` failure guard), the Chinese README gained the supported-sites keyword line, and the project skills were brought back in line with the scripts. No image change: every layer is identical to v2.17.2. `compose.yaml` needs no change.

## [2.17.2] — 2026-12-05

### Changed

- **Synced to app v2.17.2** — 91porn downloads are named after their real title again. The site moved the title out of `<title>` (now just the site name) into the video details block, which had made every download fall back to a `91porn <viewkey>` directory name. `compose.yaml` needs no change.

## [2.17.1] — 2026-12-05

### Changed

- **Synced to app v2.17.1** — repeat visits no longer re-download the page (`index.html` now carries an `ETag` and answers `304` when nothing changed), and the release script keeps `PROGRESS.md` in sync so CI no longer goes red after a release. `compose.yaml` needs no change.

## [2.17.0] — 2026-12-05

### Changed

- **Synced to app v2.17.0** — the interface was rebuilt on a small set of design tokens, phone touch targets are at least 44px, emoji icons were replaced with SVG, video cards carry less text, the grid shows a skeleton while loading, the light theme has higher contrast, and text responses are compressed. This release also contains the playback changes that v2.16.0's notes described but whose tag did not include (on-the-fly transcoding for files a phone cannot decode, Emby quality tiers, cacheable HLS segments). `compose.yaml` needs no change.

## [2.16.0] — 2026-12-04

### Changed

- **Synced to app v2.16.0** — local files a phone cannot decode (mkv, AV1 / Opus) are now transcoded on the fly, Emby playback quality can be chosen and defaults per device, the stall watchdog covers every playback mode, HLS segments are cacheable with real concurrency for desktop players, and a playback failure on a phone is now actually visible. `compose.yaml` needs no change.

## [2.15.6] — 2026-12-04

### Changed

- **Synced to app v2.15.6** — cancelling a download now stops immediately instead of running its remaining retry rounds, a worker crash can no longer starve the download pool, task APIs no longer block on a slow Emby, and stalled transfers / CDN range rejections are retried again. The yt-dlp fallback path gains 4-way fragment concurrency and the UI polls adaptively when idle. `compose.yaml` needs no change.

## [2.15.5] — 2026-12-02

### Changed

- **Synced to app v2.15.5** — desktop playback now uses only the browser's native player, and cloud direct links are probed so non-MP4 sources fall back to HLS. `compose.yaml` needs no change.

## [2.15.4] — 2026-12-01

### Changed

- **Synced to app v2.15.4** — the mobile playback page is now the browser's native player only, without the extra top bar or fullscreen hint. `compose.yaml` needs no change.

## [2.15.3] — 2026-11-28

### Changed

- **Synced to app v2.15.3** — mobile playback now prefers the browser's native fullscreen and falls back to a clean in-page player when refused. `compose.yaml` needs no change.

## [2.15.2] — 2026-11-28

### Changed

- **Synced to app v2.15.2** — mobile player controls now sit under the video frame instead of dropping to the screen bottom in the fullscreen fallback. `compose.yaml` needs no change.

## [2.15.1] — 2026-11-28

### Changed

- **Synced to app v2.15.1** — fixes duplicate download directories (91porn title fallback and same-identity directory reuse). `compose.yaml` needs no change.

## [2.15.0] — 2026-11-23

### Changed

- **Synced to app v2.15.0** — Adds the web-configured Emby library with folder browsing and direct/HLS playback, moves the runtime to Alpine with shared-library FFmpeg/ffprobe, and removes the Playwright/Chromium build path. The compressed transfer image is about 49% smaller.
- Removed the obsolete `VD_EMBY_STREAM_URL` preset line: the single `VD_EMBY_URL` now covers the library, posters, HLS and cloud direct links. Existing media and appdata mounts need no change.

## [2.14.13] — 2026-11-09

### Changed

- **Synced to app v2.14.13** — The touch poster preview layer is gone: adult covers stay blurred on touch devices, and a tap opens the native `<video controls>` player directly. `compose.yaml` needs no change.

## [2.14.12] — 2026-11-08

### Changed

- **Synced to app v2.14.12** — Playback and fullscreen both use the browser's native `<video>` controls / native video fullscreen on desktop and phones; the custom player controls were removed. `compose.yaml` needs no change.

## [2.14.11] — 2026-11-08

### Changed

- **Synced to app v2.14.11** — Opening a video now enters fullscreen automatically; desktop can return to a windowed player with `f` / Esc, while phones have fullscreen only and closing fullscreen closes the player. `compose.yaml` needs no change.

## [2.14.10] — 2026-11-08

### Changed

- **Synced to app v2.14.10** — Fullscreen playback now targets the player container, keeping keyboard shortcuts, custom controls and toast feedback usable in fullscreen. `compose.yaml` needs no change.

## [2.14.9] — 2026-11-08

### Changed

- **Synced to app v2.14.9** — Strm matching now resolves duplicate names by parent directory, cleared local media no longer triggers re-downloads, and Emby playback gained fresh-link retries, upstream 5xx recovery and a local-file fallback. `compose.yaml` needs no change.

## [2.14.8] — 2026-11-08

### Changed

- **Synced to app v2.14.8** — Emby / 115 direct playback now recovers from short-lived cloud 403s (fresh signed link, one retry, HLS fallback) and the player offers a visible retry. `compose.yaml` needs no change.

## [2.14.7] — 2026-11-08

### Changed

- **Synced to app v2.14.7** — Xiaohongshu cookie validation now checks the site's login state instead of always failing, and the first paste no longer errors when the cookie directory is absent. `compose.yaml` needs no change.

## [2.14.6] — 2026-11-08

### Changed

- **Synced to app v2.14.6** — the player now waits for a click before playing, keyboard shortcuts work regardless of focus, and failed playback shows a visible retry. `compose.yaml` needs no change.

## [2.14.5] — 2026-11-08

### Changed

- **Synced to app v2.14.5** — GitHub quality CI now uses the Chrome path supplied by `setup-chrome`, so the UI self-test runs on Linux runners. `compose.yaml` needs no change.

## [2.14.4] — 2026-11-08

### Changed

- **Synced to app v2.14.4** — the download queue removes a task and its unfinished files, cloud-backed Emby playback is proxied with Range support on mobile, and the quality CI self-test runs without a local virtualenv. `compose.yaml` needs no change.

## [2.14.3] — 2026-11-07

### Changed

- **Synced to app v2.14.3** — failed and cancelled downloads keep their partial files and can continue from the library history. `compose.yaml` needs no change.

## [2.14.2] — 2026-11-07

### Changed

- **Synced to app v2.14.2** — touch devices without hover open an adult poster full screen before playback. Desktop hover-to-reveal and click-to-play are unchanged. `compose.yaml` needs no change.

## [2.14.1] — 2026-11-07

### Changed

- **Synced to app v2.14.1** — the adult strm directory is mounted read-only next to the adult library. Matching uses the `.strm` names in that directory. Optional `VD_EMBY_STREAM_URL` points at a proxy that redirects `/Videos/{id}/stream` to the cloud file. Leave it empty to keep VOD HLS through `VD_EMBY_URL`.

## [2.14.0] — 2026-11-07

### Changed

- **Synced to app v2.14.0** — the adult library can match Emby strm items and play them as
  VOD HLS through videodock. Optional `VD_EMBY_URL`, `VD_EMBY_KEY`, `VD_EMBY_USER_ID` and
  `VD_EMBY_STRM_PREFIX` are read from the compose directory `.env`. Leave them empty to keep
  the previous local-file playback. The key is not written into `compose.yaml`.

## [2.13.4] — 2026-11-07

### Changed

- **Synced to app v2.13.4** — the app release hardens deletion, settings and subscription
  failure handling, makes metadata and directory creation safer, pins runtime dependencies
  and adds repository quality checks. `compose.yaml` needs no change.

## [2.13.3] — 2026-11-01

### Changed

- **Synced to app v2.13.3** — the app release reduces task-polling payloads, batches playback
  progress writes, avoids duplicate library I/O and bounds batch parsing and progress-update
  overhead. `compose.yaml` needs no change.

## [2.13.2] — 2026-11-01

### Changed

- **Synced to app v2.13.2** — the app release fixes category preloading and stale-response
  handling, improves grid and queue rendering, and polishes theme and keyboard accessibility.
  `compose.yaml` needs no change.

## [2.13.1] — 2026-11-01

### Changed

- **Synced to app v2.13.1** — the app release contains review fixes for media path validation,
  download defaults, cancellation and secret-safe logging, and migrates project skills to Kimi Code.
  `compose.yaml` needs no change.
- Corrected the bilingual cookie guide: the app accepts Netscape `cookies.txt` or Cookie-Editor
  JSON, has no 91-series cookie setting, and recommends a login cookie for Douyin.

## [2.13.0] — 2026-11-01

### Changed

- **Synced to app v2.13.0** — the app release adds Kuaishou (快手) and Xiaohongshu
  (小红书) adapters, including image notes that now show up in the library with a
  cover and can be viewed and deleted from the UI.
- **Compose lives in Unraid's standard location** — `compose.yaml` goes to
  `/boot/config/docker/compose/videodock/` (boot flash) and compose runs there, not
  inside `/mnt/user`: running compose in the share wedged its FUSE mount on
  2026-11-01. README quick-start commands and the compose file's comments were
  updated to match, and the supported-sites line now lists 快手 / 小红书.

## [2.12.0] — 2026-11-01

### Changed

- **Synced to app v2.12.0** — the app release adds download option groups with named
  presets, subtitles / chapters / SponsorBlock marks, batch operations with tags, and a
  library disk-usage readout with an optional quota warning. `compose.yaml` needs no
  change — everything new lives in the existing `/appdata` mount and the media library.

## [2.11.0] — 2026-11-01

### Changed

- **Synced to app v2.11.0** — the app release adds subscriptions (auto-follow): watch a YouTube
  channel or a Bilibili UP space and its new uploads are queued automatically on a per-source
  interval. `compose.yaml` needs no change — the subscription state lives in the existing
  `/appdata` mount.

## [2.10.0] — 2026-11-01

### Changed

- **Synced to app v2.10.0** — the app release adds playback progress (“continue watching”),
  a download preview, automatic retries for failed downloads and a share / quick-submit entry.
  `compose.yaml` needs no change — the preset was already correct: the new playback state
  lives in the existing `/appdata` mount, and `VD_MAX_RETRIES` is an optional override
  (default `3`).

## [2.9.5] — 2026-11-01

### Changed

- **Synced to app v2.9.5** — media URLs (video/poster) are no longer public: they now need the
  session cookie or a short-lived signed token (`?k=…`), the way Emby passes `api_key` to
  `/Videos/{id}/stream`. Anyone with a copied media link can no longer pull a video without the
  access password. `compose.yaml` needs no change — the preset was already correct.

## [2.9.4] — 2026-10-31

### Changed

- **Synced to app v2.9.4** — the app release closes an unauthenticated-deletion hole, fixes
  rename/move/delete on deployments that mount the libraries at `/adult` + `/general`, and
  makes the deploy-test E2E actually assert (it had been reporting green while every probe
  got a 302/401). `compose.yaml` needs no change — the preset was already correct.
- **Removed a stale `VD_API_PASSWORD` line from the production compose** — the app stopped
  reading a password from the environment in v2.9.0 (the password lives in the app's own
  `settings.json`), so the variable was dead weight in the deployed file. It was never part
  of this repository's `compose.yaml`.

## [2.9.3] — 2026-10-26

### Changed

- **Timezone config moved into `compose.yaml`** — added `TZ=Asia/Shanghai` to the
  `environment` block. The timezone is now set per-deployment instead of being baked into the
  image, so changing it no longer requires a rebuild. `compose.yaml` itself is the only
  deployment-preset change; the app image keeps only `tzdata`.

## [2.9.2] — 2026-10-26

### Changed

- **Synced to app v2.9.2** — container logs (`docker logs`) now carry Shanghai local
  timestamps (uvicorn `--log-config` + `TZ=Asia/Shanghai`); `PyYAML` added to the image.
  `compose.yaml` needs no change — both are baked into the image.

## [2.9.1] — 2026-10-25

### Changed

- **Synced to app v2.9.1** — container now runs in Asia/Shanghai timezone and logs
  carry Shanghai local time. The timezone is baked into the image (`TZ=Asia/Shanghai`),
  so `compose.yaml` needs no change.


### Changed

- **Synced to app v2.9.0 — access password now local.** The app no longer reads
  `VD_API_PASSWORD` from the compose environment; the password is set in the UI
  (Settings → Access password) and persisted locally, defaulting to `123456`.
  Removed the `VD_API_PASSWORD=${VD_API_PASSWORD}` line from `compose.yaml`, so the
  password can no longer leak through the deployment env. The UI still requires a
  password on every route except `/login` (a 30-day httpOnly session cookie).

## [2.8.4] — 2026-10-25

### Docs

- **Synced to app v2.8.4:** Desktop fullscreen now fills the video itself instead
  of the whole player overlay (which previously looked like the entire page went
  fullscreen). Deployment preset unchanged.

## [2.8.3] — 2026-10-24

### Docs

- **Synced to app v2.8.3:** Desktop player gained a fullscreen button and the `f`
  keyboard shortcut; iOS native playback now launches full-screen. Deployment preset
  unchanged.

## [2.8.2] — 2026-10-22

### Docs

- **Synced to app v2.8.2:** PC "All" view was empty and duplicated the category
  buttons — the sidebar now remains the single category-navigation entry point on
  desktop (content-area Adult/General buttons hidden at viewport ≥ 641px), and the
  previously-empty "All" view now merges all sites. Deployment preset unchanged.

## [2.8.1] — 2026-10-22

### Docs

- **Synced to app v2.8.1**: "Completed" count now reflects only successfully
  downloaded tasks — the sidebar "已完成" counter previously counted every entry
  in the download history (including errored/cancelled tasks and duplicate
  re-downloads); it now counts only tasks that reached the `done` state.
  `compose.yaml` deployment preset unchanged (app-only change).

## [2.8.0] — 2026-10-22

### Docs

- **Synced to app v2.8.0**: 91porn embed / short links now supported — links of the
  form `91.9p9.xyz/ev.php?VID=<token>` (and bare encrypted embed tokens) resolve to
  the same video as their `91porn.com/view_video.php?viewkey=...` counterpart; the
  adapter reads the numeric VID from the poster and reuses the main-site download
  path, deduping both forms to one library entry. `compose.yaml` deployment preset
  unchanged (app-only change).

## [2.7.6] — 2026-10-19

### Docs

- **Synced to app v2.7.6**: downloaded filenames no longer keep URL percent-encoding —
titles that yt-dlp / adapters still returned as UTF-8 URL-encoded strings (e.g.
`%E8%B1%86...`) were saved verbatim; now they URL-decode to the real title before the
on-disk name is built. `compose.yaml` deployment preset unchanged (app-only change).

## [2.7.5] — 2026-10-18

### Docs

- **Synced to app v2.7.5**: PWA install button restored (added missing `/sw.js` and
  `/icons/{name}` routes) and home-screen icon fixed — maskable icon full-bleed white so
  the Mac Dock icon has no black border and iOS home screen shows no white-sticker
  overlay. `compose.yaml` deployment preset unchanged (frontend-only app change).

## [2.7.4] — 2026-10-18

### Docs

- **Synced to app v2.7.4**: mobile "Download to Local" now saves to the Files app via file
  share; a new download-feedback toast; PWA service worker made network-first so updates push
  to phones again; theme light/dark toggle moved from the top bar into Settings (single-row
  mobile layout). `compose.yaml` deployment preset unchanged (frontend-only app change).

## [2.7.3] — 2026-10-18

### Docs

- **Synced to app v2.7.3**: mobile player control bar fixes (bottom controls no longer pushed
  off-screen on iOS Safari via `flex: 1 1 0` + `100dvh`) and removal of the redundant stop /
  fullscreen buttons from the mobile player. `compose.yaml` deployment preset unchanged
  (frontend-only app change).

## [2.7.2] — 2026-10-18

### Docs

- **Removed Emby STRM mount**: dropped the `videodock` `/mnt/cache/strm/happy:/strm/happy:ro`
  volume — the app no longer carries the Emby STRM library browse/play feature (reverted to plain
  download + playback). Deployment preset now ships only media + appdata mounts.

## [2.7.1] — 2026-10-09

- **Synced to app 2.7.1** (PWA installable to Mac Dock). No change to `compose.yaml`, env
  vars, volumes, or deployment steps — version bumped to stay aligned with the app.

## [2.2.5] — 2026-10-01

### Added

- **Resolution badge on thumbnails**: video resolution (4K/2.5K/1080p) shown in bottom-right corner of poster thumbnails. Backend extracts from `video.info.json` or falls back to ffprobe for older videos.

## [2.1.0] — 2026-07-20

### Features

- **Settings page** in the web UI: edit proxy settings (page / CDN stream / yt-dlp) live with connection test; paste raw browser cookies for 91-family, Bilibili and YouTube with one-click verification
- **Video library**: title search; tab filters (All / No cover / No info / 91)
- **Rename videos** from the web UI (per video or in bulk, 4-character short titles become full ones)
- In-app proxy changes apply instantly — no container restart

### Fixes

- Cross-device video move (re-download) now keeps the task in "download complete" state and does not re-run post-processing
- Cookie verification correctly reports 91-family cookie-less mode vs "not logged in"
- Fixed a UI glitch where the library grid stopped refreshing after downloads finished

### Docs

- Full EN/CN README with cookie retrieval guide (91 / Bilibili / YouTube)

## [2.0.0] — 2026-07-19

### Features

- **Multi-site engine**: yt-dlp based adapter for YouTube, Bilibili, Vimeo and 1000+ more sites (auto-classified by domain, `general/` subdirectory)
- In-container ffmpeg (no external volume mount needed)
- Per-engine proxy settings (`PAGE_PROXY` / `CDN_PROXY` / `YTDP_COOKIES`) and cookie support via `YTDP_COOKIES`

### Notes

- Existing 91 videos are auto-migrated into `adult/` on first start; the web UI stays fully functional while an optional migration runs in the background

## [1.0.0] — 2026-07-18

### Features

- One-container videodock (web UI + downloader), 91porn downloader with CDN stream acceleration
- Unraid compose profile: media library, appdata volume, proxy env vars, tarball deployment
