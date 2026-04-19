# Settings Reference

Most of Media Centarr is configured inside the app on the **Settings** page. Changes apply immediately and persist to the SQLite database — no restart needed.

![Settings](https://raw.githubusercontent.com/media-centarr/media-centarr/main/docs-site/assets/screenshots/settings-overview.png)

> The only settings that still live in the TOML file are `port` and `database_path` — the two keys needed before the database opens. Everything else is here. See [Configuration File](Configuration-File).

## Settings sections

The Settings page is organised by subsystem:

### Library

- **Watch Directories** — directories Media Centarr monitors for video files. Add, edit, or remove entries via the dialog. Each entry can have an optional display name and a custom images directory (artwork cache location). Changes take effect live.
- **Excluded Directories** — directories (and their subdirectories) that the watcher ignores entirely. Add or remove via the dialog.
- **File absence TTL** — how many days to retain library records for files on disconnected or unmounted drives before cleaning them up (default 30). Explicitly deleted files are removed immediately regardless.
- **Recent changes** — how many days back the "Recently added" view looks.

### System

Health check — every subsystem's status at a glance. Green = good, amber = degraded, red = broken. Click any row for detail.

Also shows version / build info, update check, and database stats. The Settings → System URL is `/settings?section=system`.

> **Note for dev builds:** The update check is inactive in dev builds. Upgrade dev builds by rebuilding from source.

### TMDB

- **API Key** — paste your key here. Test with the **Test connection** button. See [TMDB API Key](TMDB-API-Key).

### Watcher

- **Enable / disable** — turn the file watcher on/off.
- **Scan now** — force a full re-scan of all watch directories. Useful after bulk file moves.
- **Statistics** — files seen, files pending, last scan time.

### Pipeline

- **Enable / disable** — turn the identification pipeline on/off.
- **Auto-approve threshold** — confidence score (0.0–1.0, default 0.85) above which matches go to the library automatically. Lower = more permissive. See [Review Queue](Review-Queue).
- **Extras directories** — folder names treated as bonus-feature containers (`Extras`, `Featurettes`, `Special Features`, etc.). Files inside link to the parent movie as extras.

### Playback

- **mpv path** — absolute path to your mpv binary (default `/usr/bin/mpv`).
- **Socket directory** — where mpv IPC sockets live (default `/tmp`).
- **Socket timeout** — how long to wait for mpv to open its IPC socket on launch.

### Release Tracking

- **Enable / disable** — turn the daily release check on/off.
- **Region** — which regional release date to use when determining "available now."
- **Automated acquisition** — if Prowlarr is configured, whether to auto-grab available items.

### Prowlarr

- **URL** — e.g. `http://localhost:9696`.
- **API Key** — Prowlarr → Settings → General → Security → API Key.
- **Test connection** — verifies reachability and the key.

### Download Client

- **Type** — qBittorrent today; more drivers are incoming.
- **URL, username, password** — credentials for the queue-view integration. See [Download Clients](Download-Clients).

## Settings edited outside the UI

The only settings that live in `~/.config/media-centarr/media-centarr.toml` are:

- `port`
- `database_path`

See [Configuration File](Configuration-File) for the full TOML reference.

## Passwords are UI-only

One category of setting is **never** read from the TOML file, by design: the download-client password. It must be set in the Settings page. This prevents accidental commits to dotfiles or inclusion in config backups.
