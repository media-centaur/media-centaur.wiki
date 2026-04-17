# First Run

Once [Installation](Installation) is complete, you have a service listening on `http://127.0.0.1:4000` (release) or `http://localhost:4001` (dev). Here's what to do next.

## 1. Open the UI

Open the listed URL in any browser. You'll land on the library page — empty on a fresh install.

## 2. Set your TMDB API key

Click **Settings** in the top bar, then **TMDB**. Paste the API key from [themoviedb.org](https://www.themoviedb.org/settings/api) and save. The key takes effect immediately — no restart required.

See [TMDB API Key](TMDB-API-Key) if you don't have one yet.

## 3. Tell Media Centarr where your videos live

This is the one setting that lives in a config file rather than the Settings page, because the file watcher needs to know before the app boots.

```sh
mkdir -p ~/.config/media-centarr
cp ~/.local/lib/media-centarr/current/share/defaults/media-centarr.toml \
   ~/.config/media-centarr/media-centarr.toml
```

Edit `~/.config/media-centarr/media-centarr.toml` and set `watch_dirs`:

```toml
watch_dirs = [
  { dir = "/mnt/media/Movies" },
  { dir = "/mnt/media/TV" },
]
```

Then restart:

```sh
systemctl --user restart media-centarr.service
```

More detail: **[Adding Your Library](Adding-Your-Library)** and **[Configuration File](Configuration-File)**.

## 4. Enable the Watcher and Pipeline

Back in **Settings**, find the **Watcher** and **Pipeline** toggles and turn both on. The Watcher scans your `watch_dirs` for video files. The Pipeline identifies them via TMDB and downloads artwork.

Give it a minute. Library cards will start to appear in real time as the Pipeline processes your files. No refresh needed — Phoenix LiveView pushes updates live.

## 5. (Optional) Configure Prowlarr

If you want Media Centarr to search and grab downloads too, see **[Prowlarr Integration](Prowlarr-Integration)**. Entirely optional — skip it if you only need library management.

## What happens in the background

As the Watcher finds files, the Pipeline processes each one through these stages:

1. **Parse** — extract title, year, season, episode from the filename.
2. **Search** — look up candidates on TMDB.
3. **Score** — pick the best match with a confidence score.
4. **Auto-approve or review** — high-confidence matches (≥ 0.85) go straight to your library; lower-confidence matches wait in the [Review Queue](Review-Queue).
5. **Fetch artwork** — poster, backdrop, logo, thumbnail.

Your files are never moved, renamed, or modified. Media Centarr only reads them.

## Troubleshooting

See **[Troubleshooting](Troubleshooting)** if the Watcher doesn't detect your files, TMDB isn't matching, or the service won't start.
