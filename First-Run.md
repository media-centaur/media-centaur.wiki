# First Run

Once [Installation](Installation) is complete, you have a service listening on `http://localhost:2160` (release) or `http://localhost:1080` (dev). Here's what to do next.

## Setup Tour

Open the listed URL and Media Centaur will redirect you to a guided **Setup Tour** at `/setup`. The tour is eight pages long: a welcome screen, six configuration steps, and a final summary.

1. **Welcome** — short intro describing what the tour will cover and what's optional.
2. **Media directories** — where your video files live.
3. **TMDB** — your API key (used for metadata, posters, and release tracking).
4. **mpv** — the media player Media Centaur launches when you press Play.
5. **ffprobe** — used to detect embedded subtitle tracks. Auto-detected on common Linux/macOS paths.
6. **Prowlarr** *(optional)* — indexer aggregator for in-app search.
7. **Download client** *(optional)* — qBittorrent / Transmission, for grab-progress tracking.
8. **Summary** — review every component with status glyphs (✓ / ! / ✗ / —) and an Edit link back to anything that still needs work.

Each configuration step names what it is, states its current status, and lists **What you'll need**. Inputs and the **Test connection** button live below.

Binary steps (mpv, ffprobe) auto-detect the executable across `/usr/bin`, `/usr/local/bin`, `/opt/homebrew/bin`, `/snap/bin`, and `~/.local/bin` — pick one of the detected paths or type your own.

Media directories and TMDB are required: **Next** stays disabled on those two steps until they're satisfied, and neither offers a per-step **Skip**. The optional steps do.

**Skip the tour**, in the header, jumps straight to the summary from wherever you are — use it if you don't have a media path or a TMDB key to hand yet. The summary lists what's still incomplete, with an **Edit** link per item, and **Finish** works from there regardless. Nothing is lost: everything the tour sets can be set later in Settings.

Click **Finish** and the tour stays out of the way on subsequent launches. You can re-run it anytime from **Settings → Overview → Run setup tour**. If you finish with required pieces still broken, Settings → Overview shows a dismissible red banner so the situation doesn't quietly persist.

The rest of this page covers each piece in more detail — useful if you want to skip the tour or reconfigure something later.

## 1. Open the UI

Open the listed URL in any browser. You'll land on the library page — empty on a fresh install.

## 2. Set your TMDB API key

Click **Settings** in the sidebar, then **TMDB**. Paste the API key from [themoviedb.org](https://www.themoviedb.org/settings/api) and press **Save**, which stores the key and tests it. Importing your files, Search's search and shelves, Rematch and Review → Search TMDB all wait for a passing test. Files found before then are imported as soon as it passes.

See [TMDB API Key](TMDB-API-Key) if you don't have one yet.

## 3. Tell Media Centaur where your videos live

Go to **Settings → Library → Media Directories** and click **Add directory**. Type or paste the path to your video folder (e.g. `/mnt/media/Movies`) and save. Repeat for each top-level directory you want watched. Changes take effect immediately — no restart required.

More detail: **[Adding Your Library](Adding-Your-Library)**.

## 4. Enable the Services

Open **Settings → Services**. Turn on **File watching**, **Media import**, and **Artwork downloads**. File watching detects video files in your media directories. Media import identifies them via TMDB. Artwork downloads fetches posters and backdrops.

Give it a minute. Library cards will start to appear in real time as media import processes your files. No refresh needed — updates push live.

## 5. (Optional) Configure Prowlarr

If you want Media Centaur to search and grab downloads too, see **[Prowlarr Integration](Prowlarr-Integration)**. Entirely optional — skip it if you only need library management.

## What happens in the background

As file watching finds files, media import processes each one through these stages:

1. **Parse** — extract title, year, season, episode from the filename.
2. **Search** — look up candidates on TMDB.
3. **Score** — pick the best match with a confidence score.
4. **Auto-approve or review** — high-confidence matches (≥ 0.85) go straight to your library; lower-confidence matches wait in the [Review Queue](Review-Queue).
5. **Fetch artwork** — poster, backdrop, logo, thumbnail.

Your files are never moved, renamed, or modified. Media Centaur only reads them.

## Troubleshooting

See **[Troubleshooting](Troubleshooting)** if new files aren't being detected, TMDB isn't matching, or the service won't start.
