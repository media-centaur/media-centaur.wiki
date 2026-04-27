# Browsing Your Library

The Library page is the front door of the UI — a grid of posters, keyboard- and gamepad-navigable, designed to drive a TV from across the room.

[![Library grid](https://raw.githubusercontent.com/media-centarr/media-centarr/main/docs-site/assets/screenshots/library-grid.png)](https://cdn.jsdelivr.net/gh/media-centarr/media-centarr-assets@main/screenshots/library-grid.png)

## Page layout

The Library page is split into three zones, top to bottom:

1. **Continue Watching** — anything you've started but not finished. Cards use a horizontal "backdrop" layout instead of the standard poster, so it's obvious at a glance what's mid-stream.
2. **Library** — the main grid of every top-level entity in your library: movies, TV series, and movie series (e.g. "The Lord of the Rings" as a parent of the three films). Cards show poster artwork, title, year, and a small progress indicator for anything you've started watching.
Release-tracking results for follow-ups to titles you already own now live on their own page — click **Upcoming** in the sidebar (or `/upcoming`). See [Release Tracking](Release-Tracking).

Newly-added and newly-scraped entries appear live via Phoenix LiveView — no refresh needed.

## Selecting and opening

Use keyboard or gamepad (see [Keyboard & Gamepad](Keyboard-and-Gamepad)) or click with a mouse. Selecting a card opens its detail panel; press Play (`p` / Start) from there to begin playback at the correct resume point (see [Playback](Playback)).

## Search and filters

The toolbar above the grid filters by title and other facets. Press `Backspace` (or Y on the gamepad) to clear the active filter and return focus to the grid.

## Spoiler-free mode

If you'd rather not see episode titles, descriptions, or thumbnails for unwatched episodes, turn on **Settings → Preferences → Spoiler-free mode**. Hidden details reveal once you start watching the episode (or the season).

## Watch History

Click **History** in the sidebar (or navigate to `/history`) to see a heatmap of your viewing activity over time, with a chronological list of every play, pause, and completion. The page is keyboard- and gamepad-navigable; per-event delete is available on focus.

The sidebar itself is grouped into two sections to keep the cinematic surfaces ("Watch") visually separated from the operator surfaces ("System" — Downloads, Status, Review, Settings).

## Entity pages

Opening a TV series drills into its seasons and episodes. Opening a movie series shows the child films. Each leaf item shows its file, resolution, and whether you've watched it.

[![Movie detail](https://raw.githubusercontent.com/media-centarr/media-centarr/main/docs-site/assets/screenshots/library-detail-movie.png)](https://cdn.jsdelivr.net/gh/media-centarr/media-centarr-assets@main/screenshots/library-detail-movie.png)

[![TV series detail](https://raw.githubusercontent.com/media-centarr/media-centarr/main/docs-site/assets/screenshots/library-detail-tv.png)](https://cdn.jsdelivr.net/gh/media-centarr/media-centarr-assets@main/screenshots/library-detail-tv.png)

Indie and public-domain content that TMDB doesn't carry episode stills for still renders cleanly — Media Centarr falls back to tasteful placeholder tiles that match the dark theme instead of broken-image boxes.

[![Indie TV detail](https://raw.githubusercontent.com/media-centarr/media-centarr/main/docs-site/assets/screenshots/library-detail-tv-pioneer.png)](https://cdn.jsdelivr.net/gh/media-centarr/media-centarr-assets@main/screenshots/library-detail-tv-pioneer.png)

From an entity page, you can:

- **Play** — start playback with resume handled automatically.
- **Mark watched** / **mark unwatched** — manually adjust progress.
- **View identifiers** — the TMDB ID and any other linked external IDs.

## Real-time updates

Everything the backend does is pushed to the UI live. New file detected, metadata fetched, artwork downloaded, playback started on another client — all appear in real time, no refresh needed.

## Related

- **[Playback](Playback)** — what happens when you hit Play.
- **[Keyboard & Gamepad](Keyboard-and-Gamepad)** — full input reference.
- **[Review Queue](Review-Queue)** — files that couldn't be matched confidently.
