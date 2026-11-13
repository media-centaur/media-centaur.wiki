# Backup & Restore

Your library data lives in three places. Back up all three and you can restore a working install onto a new machine.

## What to back up

| Path | What's in it |
|---|---|
| `~/.local/share/media-centaur/media-centaur.db` | The SQLite database — library entries, watch progress, watch history, media directories, excluded directories, all settings edited in the UI (TMDB key, Prowlarr credentials, mpv paths, etc.), release tracking, acquisition grabs. **This is by far the most important file** — virtually everything you've configured lives here. |
| `<media_dir>/.media-centaur/images/` | Downloaded artwork (posters, backdrops, logos, thumbs). One such directory lives inside **each** of your media directories (override-able per-directory in Settings). Losing these means re-downloading from TMDB — bandwidth and time, not catastrophic. |
| `~/.local/share/media-centaur/images/tmdb/` | **Skippable.** Temporary artwork for titles you track or download that aren't in your library yet. Media Centaur re-downloads it on demand and cleans it up automatically (7 days after last use, once nothing references the title), so there's no need to back it up. |
| `~/.config/media-centaur/media-centaur.toml` | Tiny config file — only `port` and an optional `database_path` live here. Trivially easy to recreate by hand, but backing it up avoids retyping. |

## Notes

- If you configured a non-default `database_path` in your TOML, back up that path instead of `~/.local/share/media-centaur/media-centaur.db`.
- If you configured a custom `images_dir` per media directory, back up those paths instead of the default `.media-centaur/images/`.
- `SECRET_KEY_BASE` is **not** data — it's a per-install secret. You can regenerate it on a restore (`mix phx.gen.secret`); doing so invalidates any signed cookies / sessions, which is harmless for a single-user LAN install.
- **Your video files are owned by you and live wherever you put them. Media Centaur never moves, deletes, or modifies them** — they don't need to be backed up through Media Centaur; back them up as part of your normal media storage.

## A simple backup strategy

A nightly backup of the three paths above — rsync to another disk, or [restic](https://restic.net/) / [borg](https://borgbackup.readthedocs.io/) to remote storage — is sufficient.

Example rsync snippet:

```sh
rsync -a --delete \
  ~/.local/share/media-centaur/ \
  ~/.config/media-centaur/ \
  /mnt/media/*/.media-centaur/images/ \
  /mnt/backup/media-centaur/
```

(Adjust paths to match your setup.)

## Snapshots taken before an update

Before an update changes the database, Media Centaur copies it to a `snapshots/` directory beside the database file (by default `~/.local/share/media-centaur/snapshots/`). A snapshot is named for when it was taken and the version that was about to be installed, for example `media-centaur-20261113T101500Z-before-2.17.0.db`. An update that changes nothing in the database takes no snapshot. The newest 3 are kept.

A snapshot is a complete database. To go back to one:

1. Stop the service: `systemctl --user stop media-centaur.service`.
2. Replace `media-centaur.db` with the snapshot, and delete `media-centaur.db-wal` and `media-centaur.db-shm` if they exist.
3. Then either:
   - stay on the installed version: re-run the installer with `--update --force` ([Troubleshooting](Troubleshooting#reset-by-re-running-the-installer)), which applies the update's database changes to the restored copy; or
   - go back to the previous version: point `~/.local/lib/media-centaur/current` at the previous release's directory under `releases/`. The snapshot is the database that version last ran with.
4. Start the service.

If a snapshot cannot be written, for example because the disk is full, the update stops before it changes anything and the installed version keeps running.

Snapshots are not a backup: they sit on the same disk as the database and only exist after updates. They contain everything the database does, including your API keys, and are readable by your user only.

## Restoring

On the new machine:

1. Install Media Centaur ([Installation](Installation)).
2. Stop the service: `systemctl --user stop media-centaur.service`.
3. Copy `~/.config/media-centaur/media-centaur.toml` back from your backup.
4. Copy `~/.local/share/media-centaur/media-centaur.db` back.
5. Copy the `.media-centaur/images/` contents back into each media directory.
6. Start the service: `systemctl --user start media-centaur.service`.

Your library, progress, settings, and artwork are exactly as they were. No re-scraping required.

## Related

- **[Configuration File](Configuration-File)** — what goes in the TOML.
- **[Installation](Installation)** — for the initial install on the new machine.
