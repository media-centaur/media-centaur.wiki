# Configuration File

As of v0.14.0, Media Centarr is configured almost entirely inside the app on the **Settings** page. The TOML file is now **minimal** — it holds only the two keys that must exist before the database can be opened.

## Location

```
~/.config/media-centarr/media-centarr.toml
```

If this file is missing, built-in defaults are used. If it exists but has invalid TOML syntax, a warning is logged and defaults are used.

A complete template ships with the release at `~/.local/lib/media-centarr/current/share/defaults/media-centarr.toml`.

## TOML-only keys

| Key | Type | Default | Purpose |
|---|---|---|---|
| `port` | integer | `2160` | TCP port the HTTP server listens on |
| `database_path` | string | `~/.local/share/media-centarr/media-centarr.db` | SQLite file |

Everything else — watch directories, excluded directories, TMDB API key, Prowlarr URL + key, download client settings, MPV path, extras dirs, file absence TTL, auto-approve threshold, and so on — is stored in the Settings database and edited through the Settings UI. Changes apply immediately; no restart required.

## Minimal TOML example

```toml
# TCP port the web interface listens on.
port = 2160

# Path to the SQLite database file.
database_path = "~/.local/share/media-centarr/media-centarr.db"
```

That's it. There is nothing else to put here.

## Migrating from an older TOML (v0.13.x and earlier)

Older versions kept watch directories, excluded directories, TMDB key, pipeline settings, and playback settings in the TOML file. **You do not need to clean these up manually.**

On first boot after upgrading to v0.14.0 or later, Media Centarr reads any runtime keys it finds in the TOML file, imports them into the Settings database, and then ignores those keys going forward. Your existing configuration is preserved exactly.

After migration, editing the imported keys in the TOML file has no effect. Use the Settings UI instead.

## Applying changes

Changes to `port` or `database_path` require a restart:

```sh
systemctl --user restart media-centarr.service
```

All other settings (managed in the UI) apply immediately — no restart needed.

## Related

- **[Adding Your Library](Adding-Your-Library)** — adding watch directories in Settings → Library.
- **[Settings Reference](Settings-Reference)** — all in-app settings.
