# Configuration File

Most of Media Centarr is configured inside the app, on the **Settings** page. A small number of *structural* settings have to be in a TOML file because they're needed before the app boots.

**The setting you almost certainly need to edit is `watch_dirs`**. See [Adding Your Library](Adding-Your-Library) for the dedicated walk-through.

## Location

```
~/.config/media-centarr/media-centarr.toml
```

If this file is missing, built-in defaults are used. If it exists but has invalid TOML syntax, a warning is logged and defaults are used.

A complete template ships with the release at `~/.local/lib/media-centarr/current/share/defaults/media-centarr.toml`.

## TOML-only keys

| Key | Type | Default | Purpose |
|---|---|---|---|
| `watch_dirs` | array | `[]` | Directories to watch for video files |
| `exclude_dirs` | array | `[]` | Directories to skip during watching |
| `database_path` | string | `~/.local/share/media-centarr/media-centarr.db` | SQLite file |
| per-watch-dir `images_dir` | string | `{dir}/.media-centarr/images` | Artwork cache location |
| `file_absence_ttl_days` | integer | `30` | How many days to retain records for files on disconnected drives |

Everything else (TMDB, Prowlarr, download client, playback, pipeline tuning, release tracking) is editable in **Settings** while the app is running.

**The download-client password is the only setting that is never read from TOML by design** — it must be set in the UI, so it can't be accidentally committed to dotfiles or included in config backups.

## Full template

```toml
# Path to the SQLite database file.
database_path = "~/.local/share/media-centarr/media-centarr.db"

# Directories containing video/media files. Watched for additions and
# removals. May be on removable or network drives. Add multiple entries
# to watch across drives.
#
# Each watch directory can specify its own images_dir for artwork
# caching. If omitted, defaults to {dir}/.media-centarr/images.
watch_dirs = [
  { dir = "/mnt/videos/Videos" },
]

# Directories to exclude from watching. Files inside these directories
# (and their subdirectories) are ignored by both inotify and manual
# scans. Paths are expanded (~ resolved). Must be absolute paths.
exclude_dirs = []

# Number of days to retain database records for files on disconnected /
# unmounted drives before cleaning them up. Explicitly deleted files are
# cleaned up immediately regardless of this setting.
file_absence_ttl_days = 30

[tmdb]
# TMDB API key. Alternatively set TMDB_API_KEY in secrets.env, or
# paste into Settings → TMDB → API Key.
api_key = ""

[pipeline]
# Confidence threshold (0.0–1.0). Matches at or above go to the library
# automatically; below go to the Review Queue.
auto_approve_threshold = 0.85

# Directory names (case-insensitive) treated as bonus-feature containers.
# Files inside are linked to the parent movie as extras.
extras_dirs = [
  "Extras", "Featurettes", "Special Features",
  "Behind The Scenes", "Bonus", "Deleted Scenes",
]

[playback]
mpv_path = "/usr/bin/mpv"
socket_dir = "/tmp"
socket_timeout_ms = 5000
```

## Watch-directory forms

Three equivalent ways to express watch dirs:

```toml
# Plain string — uses default images directory
watch_dirs = ["/mnt/media"]

# Inline table — custom images directory per entry
watch_dirs = [
  { dir = "/mnt/media", images_dir = "/mnt/media/.cache/images" },
  { dir = "/mnt/videos" }
]

# Legacy single directory (converted to watch_dirs internally)
media_dir = "/mnt/media"
```

All paths support `~` expansion.

## Applying changes

After editing the TOML file:

```sh
systemctl --user restart media-centarr.service
```

Changes via the in-app Settings page apply immediately — no restart required.

## Related

- **[Adding Your Library](Adding-Your-Library)** — the walk-through.
- **[Settings Reference](Settings-Reference)** — the in-app settings page.
