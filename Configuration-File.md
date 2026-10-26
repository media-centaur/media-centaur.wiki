# Configuration File

Media Centaur is configured almost entirely inside the app on the **Settings** page. The TOML file is **minimal** — it holds only *bootstrap state*: the values the app needs before its database can be opened, plus the initial media-directory seed.

## Location

```
~/.config/media-centaur/media-centaur.toml
```

If this file is missing, built-in defaults are used. If it exists but has invalid TOML syntax, a warning is logged and defaults are used.

A complete template ships with the release at `~/.local/lib/media-centaur/current/share/defaults/media-centaur.toml`.

## TOML keys

| Key | Type | Default | Purpose |
|---|---|---|---|
| `database_path` | string | `~/.local/share/media-centaur/media-centaur.db` | SQLite file |
| `port` | integer | `2160` | TCP port the HTTP server listens on |
| `bind` | string | `"127.0.0.1"` | Address the HTTP server listens on. The default is reachable from this computer only. `"0.0.0.0"` lets devices on your network reach it; only devices paired in Settings → Players are admitted (see [Settings Reference](Settings-Reference#players)). |
| `media_dirs` | array | — | **First-boot seed only** for your media directories. Imported into the database the first time the app starts with no media directories set, then managed in Settings → Library. |
| `background_services` | boolean | `true` | Whether this instance does anything on its own: watching your media directories, importing, fetching artwork, grabbing releases, talking to relays, checking for updates. `false` starts an instance that only serves pages — for a second copy you point at a copy of your database, never for your real install. |

Everything else — excluded directories, data directory, TMDB API key, Prowlarr URL + key, download client settings, MPV path, extras dirs, file absence TTL, auto-approve threshold, release-tracking intervals, update behaviour, and so on — is stored in the Settings database and edited through the Settings UI. Changes apply immediately; no restart required.

**A runtime setting placed in the TOML is ignored.** The database is the single source of truth for everything except the bootstrap keys above.

## Minimal TOML example

```toml
# Path to the SQLite database file.
database_path = "~/.local/share/media-centaur/media-centaur.db"

# TCP port the web interface listens on.
port = 2160

# Address the web interface listens on. "0.0.0.0" opens it to paired
# devices on your network; the default keeps it to this computer.
bind = "127.0.0.1"

# Optional: seed your media directories on first boot. After the first
# start these are managed in Settings → Library and edits here are ignored.
media_dirs = ["/mnt/media/movies", "/mnt/media/tv"]
```

For most installs, `database_path` and `port` are all you need — the Setup wizard adds your media directories through the UI.

## Coming from an older TOML

Older versions kept media directories, TMDB key, pipeline, and playback settings in the TOML file. **You do not need to clean these up** — leftover runtime keys are simply ignored.

Media directories were previously called *watch directories*. As of v1.8.0 the old `watch_dirs` key is no longer accepted: a TOML that still carries it stops startup with a message naming `media_dirs`. Rename the key and start the service again. Settings stored in the database are renamed automatically on update.

- **Media directories** are still seeded from the TOML on first boot, so they carry over automatically.
- **Other settings** are no longer imported from the TOML. If you upgraded through earlier versions (v0.14 – v0.83), those values were already imported into your database and are preserved. If you are jumping from a very old version straight to the current one, re-enter any non-default preferences once on the **Settings** page.

## Applying changes

Changes to `database_path`, `port` or `bind` require a restart:

```sh
systemctl --user restart media-centaur.service
```

All other settings (managed in the UI) apply immediately — no restart needed.

## Related

- **[Adding Your Library](Adding-Your-Library)** — adding media directories in Settings → Library.
- **[Settings Reference](Settings-Reference)** — all in-app settings.
