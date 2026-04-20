# Backup & Restore

Your library data lives in three places. Back up all three and you can restore a working install onto a new machine.

## What to back up

| Path | What's in it |
|---|---|
| `~/.local/share/media-centarr/media-centarr.db` | The SQLite database — library entities, watch progress, watch history, watch directories, excluded directories, all settings edited in the UI (TMDB key, Prowlarr credentials, mpv paths, etc.), release tracking, acquisition grabs. **This is by far the most important file** — virtually everything you've configured lives here. |
| `<watch_dir>/.media-centarr/images/` | Downloaded artwork (posters, backdrops, logos, thumbs). One such directory lives inside **each** of your watch directories (override-able per-directory in Settings). Losing these means re-downloading from TMDB — bandwidth and time, not catastrophic. |
| `~/.config/media-centarr/media-centarr.toml` | Tiny config file — only `port` and an optional `database_path` live here. Trivially easy to recreate by hand, but backing it up avoids retyping. |

## Notes

- If you configured a non-default `database_path` in your TOML, back up that path instead of `~/.local/share/media-centarr/media-centarr.db`.
- If you configured a custom `images_dir` per watch directory, back up those paths instead of the default `.media-centarr/images/`.
- `SECRET_KEY_BASE` is **not** data — it's a per-install secret. You can regenerate it on a restore (`mix phx.gen.secret`); doing so invalidates any signed cookies / sessions, which is harmless for a single-user LAN install.
- **Your video files are owned by you and live wherever you put them. Media Centarr never moves, deletes, or modifies them** — they don't need to be backed up through Media Centarr; back them up as part of your normal media storage.

## A simple backup strategy

A nightly backup of the three paths above — rsync to another disk, or [restic](https://restic.net/) / [borg](https://borgbackup.readthedocs.io/) to remote storage — is sufficient.

Example rsync snippet:

```sh
rsync -a --delete \
  ~/.local/share/media-centarr/ \
  ~/.config/media-centarr/ \
  /mnt/media/*/.media-centarr/images/ \
  /mnt/backup/media-centarr/
```

(Adjust paths to match your setup.)

## Restoring

On the new machine:

1. Install Media Centarr ([Installation](Installation)).
2. Stop the service: `systemctl --user stop media-centarr.service`.
3. Copy `~/.config/media-centarr/media-centarr.toml` back from your backup.
4. Copy `~/.local/share/media-centarr/media-centarr.db` back.
5. Copy the `.media-centarr/images/` contents back into each watch directory.
6. Start the service: `systemctl --user start media-centarr.service`.

Your library, progress, settings, and artwork are exactly as they were. No re-scraping required.

## Related

- **[Configuration File](Configuration-File)** — what goes in the TOML.
- **[Installation](Installation)** — for the initial install on the new machine.
