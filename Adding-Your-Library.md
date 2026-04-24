# Adding Your Library

Media Centarr watches directories you point it at. It never moves, renames, or modifies your files — only reads them and stores metadata in its own database.

[![Library settings](https://raw.githubusercontent.com/media-centarr/media-centarr/main/docs-site/assets/screenshots/settings-library.png)](https://raw.githubusercontent.com/media-centarr/media-centarr/main/docs-site/assets/screenshots/4k/settings-library.png)

## Where to add watch directories

Watch directories are managed in **Settings → Library → Watch Directories**. Click **Add directory** to open the dialog, type or paste the path, and save. The new directory is picked up immediately — no restart required.

You can also set an optional **display name** (shown in the UI instead of the raw path) and a custom **images directory** (where artwork is cached; defaults to `{dir}/.media-centarr/images`).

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

Some folders are worth skipping entirely. Go to **Settings → Library → Excluded Directories** and add any path you want the watcher to ignore. Files inside excluded directories (and their subdirectories) are skipped by both inotify and manual scans.

Common candidates: incomplete-download directories, personal videos, behind-the-scenes extras you don't want catalogued.

## Removable and network drives

Watch directories can live on removable or network drives. If a drive disappears (unplugged, unmounted, NFS timeout), Media Centarr keeps the library entries for the **File absence TTL** you've configured in Settings → Library (default 30 days). Re-plug the drive within that window and everything resumes — no re-scraping needed.

Files that are explicitly deleted are removed from the library immediately regardless of this TTL.

## After adding a directory

The Watcher starts scanning the new directory immediately. To check progress:

- The **Status** page (`/status`) shows per-directory file counts and last-scan times.
- **Settings → Services → Scan now** forces a full re-scan of every watch directory.
- Open the Console (`` ` ``) and filter to `:watcher` to watch events in real time.

Library cards appear as the Pipeline identifies each file. No page refresh needed — updates push live via Phoenix LiveView.

## Related

- **[Configuration File](Configuration-File)** — the minimal TOML file (port + database path only).
- **[Review Queue](Review-Queue)** — for low-confidence matches that need a human decision.
