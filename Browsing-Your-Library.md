# Browsing Your Library

The Library page (`/library`) is the catalog browser — a grid of every top-level entity in your library, designed for keyboard, gamepad, or mouse from across the room.

[![Library grid](https://raw.githubusercontent.com/media-centarr/media-centarr/main/docs-site/assets/screenshots/library-grid.png)](https://cdn.jsdelivr.net/gh/media-centarr/media-centarr-assets@main/screenshots/library-grid.png)

## What's on the page

The Library page is a single-purpose surface: a poster grid with a toolbar.

- **Type tabs** — All / Movies / TV / Movie Series / Videos. Counts shown per tab.
- **Sort** — recently added, alphabetical, or by year.
- **Filter** — text search across titles.
- **Poster grid** — every entity, with poster artwork, title, year, and a small progress indicator if you've started watching.

Newly-added and newly-scraped entries appear live via Phoenix LiveView — no refresh needed.

## What it no longer does

In an earlier version, `/` did three jobs at once — Continue Watching, Browse, Upcoming. Each now has its own page:

- **Continue Watching** moved to the [Home page](Home-Page) (`/`) as the first row.
- **Upcoming** moved to its own page at [Upcoming](Release-Tracking) (`/upcoming`).
- **Library** stayed as the catalog browser, now at `/library`.

Old `/?zone=continue`, `/?zone=upcoming`, and `/?zone=library` URLs redirect automatically.

## Selecting and opening

Use keyboard or gamepad (see [Keyboard & Gamepad](Keyboard-and-Gamepad)) or click with a mouse. Selecting a card opens its detail panel; press Play (`p` / Start) from there to begin playback at the correct resume point (see [Playback](Playback)).

## Search and filters

The toolbar above the grid filters by title and by type. Press `Backspace` (or Y on the gamepad) to clear the active filter and return focus to the grid.

## Spoiler-free mode

If you'd rather not see episode titles, descriptions, or thumbnails for unwatched episodes, turn on **Settings → Preferences → Spoiler-free mode**. Hidden details reveal once you start watching the episode (or the season).

## Sidebar grouping

The sidebar groups Watch surfaces (Home, Library, Upcoming, History) at the top and System surfaces (Downloads, Status, Review, Settings) below in a smaller, dimmer style. The split keeps the cinematic surfaces visually separate from the operator surfaces.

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

- [Home Page](Home-Page) — the cinematic landing that surfaces Continue Watching and Recently Added.
- [Playback](Playback) — what happens when you hit Play.
- [Keyboard & Gamepad](Keyboard-and-Gamepad) — full input reference.
- [Review Queue](Review-Queue) — files that couldn't be matched confidently.
