# Adding Your Library

Media Centarr watches directories you point it at. It never moves, renames, or modifies your files — only reads them and stores metadata in its own database.

## Where to put the setting

Watch directories live in the TOML config file (not the Settings page), because the file watcher needs to know before the app boots.

```
~/.config/media-centarr/media-centarr.toml
```

Three forms are accepted:

```toml
# Plain string — uses the default images directory
watch_dirs = ["/mnt/media"]

# Inline table — you can override the images directory per entry
watch_dirs = [
  { dir = "/mnt/media/Movies" },
  { dir = "/mnt/media/TV" },
  { dir = "/mnt/media/Downloads/complete", images_dir = "/mnt/cache/images" },
]
```

Paths support `~` expansion.

Default images directory for each watch dir: `{dir}/.media-centarr/images`.

## What a watch directory should contain

Any folder structure works — Media Centarr figures out what's a movie vs. a TV show from filenames:

```
/mnt/media/Movies/
    Dune (2021)/Dune.2021.2160p.mkv
    The Matrix (1999).mkv

/mnt/media/TV/
    The Expanse/Season 01/S01E01.mkv
    The Expanse/Season 01/S01E02.mkv
    ...
```

Organised sub-folders (one per title, one per season) produce the best matches, but messy flat folders work too — the parser handles most common filename conventions.

## Excluding folders

Some folders are worth skipping entirely:

```toml
exclude_dirs = [
  "/mnt/media/Downloads/incomplete",
  "/mnt/media/personal-videos",
]
```

Files inside excluded directories (and their subdirectories) are ignored by both inotify and manual scans. Paths must be absolute.

## Removable and network drives

Watch directories can live on removable or network drives. If a drive disappears (unplugged, unmounted, NFS timeout), Media Centarr keeps the library entries for `file_absence_ttl_days` (default 30). Re-plug the drive within that window and everything resumes — no re-scraping needed.

Files that are explicitly deleted are removed from the library immediately regardless of this TTL.

## After editing the config

```sh
systemctl --user restart media-centarr.service
```

Then turn the Watcher and Pipeline on in **Settings** (if not already) and watch the library fill up in real time.

## Related

- **[Configuration File](Configuration-File)** — full TOML reference.
- **[Review Queue](Review-Queue)** — for low-confidence matches that need a human decision.
