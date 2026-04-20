# First Run

Once [Installation](Installation) is complete, you have a service listening on `http://localhost:2160` (release) or `http://localhost:1080` (dev). Here's what to do next.

## 1. Open the UI

Open the listed URL in any browser. You'll land on the library page — empty on a fresh install.

## 2. Set your TMDB API key

Click **Settings** in the sidebar, then **TMDB**. Paste the API key from [themoviedb.org](https://www.themoviedb.org/settings/api) and save. Click **Test connection** to confirm the key works — TMDB-dependent features (Rematch, Track New Releases, Review → Search TMDB) only appear once the test passes.

See [TMDB API Key](TMDB-API-Key) if you don't have one yet.

## 3. Tell Media Centarr where your videos live

Go to **Settings → Library → Watch Directories** and click **Add directory**. Type or paste the path to your video folder (e.g. `/mnt/media/Movies`) and save. Repeat for each top-level directory you want watched. Changes take effect immediately — no restart required.

More detail: **[Adding Your Library](Adding-Your-Library)**.

## 4. Enable the Services

Open **Settings → Services**. Turn on **Watchers**, **Pipeline**, and **Image Pipeline**. The Watcher scans your watch directories for video files. The Pipeline identifies them via TMDB. The Image Pipeline downloads artwork.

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
