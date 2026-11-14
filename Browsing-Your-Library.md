# Browsing Your Library

The Library page (`/library`) is the catalog browser — a grid of every entry in your library, designed for keyboard, gamepad, or mouse from across the room.

[![Library grid](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/library-grid.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/library-grid.png)

## What's on the page

The Library page is a single-purpose surface: a poster grid with a toolbar.

- **Type tabs** — All / Movies / TV / Movie Series / Videos. Counts shown per tab.
- **Sort** — recently added, recently watched, alphabetical, or by year. Recently watched puts the titles you played most recently first; titles you have never played sort last.
- **Filter** — text search across titles.
- **Poster grid** — every entry, with poster artwork, title, year, and a small progress indicator if you've started watching.

Newly-added and newly-scraped entries appear live — no refresh needed.

## Movies that belong to TMDB collections

Some films TMDB tracks are part of a collection — a trilogy's three parts, a franchise's sequels — grouped under a shared collection entry. What you see in the grid depends on how many films from that collection you actually own:

- **One film from the collection** — appears as a regular movie tile. The collection is recorded in the background (so the metadata is preserved), but no extra wrapper container is shown. Clicking opens the movie's detail directly.
- **Two or more films from the collection** — they group under a single collection tile. Click to drill into the collection page and pick a film.

Add a second film from the same collection later and the two regroup automatically. Remove one and a singleton collection ungroups back into a regular movie tile.

The collection tile is a Library-grid concept. On the [Home page](Home-Page), Continue watching, Recently added, and the hero rotation always show the individual film — its own artwork, its own progress bar — never the collection wrapper. A film you're partway through appears on Continue watching as that film; clicking it opens the collection page with that film already showing. Finish a film and the collection drops off Continue watching until you start the next one — the next part is on the collection page's poster strip when you want it.

## What it no longer does

In an earlier version, `/` did three jobs at once — Continue Watching, Browse, Upcoming. Each now has its own home:

- **Continue Watching** moved to the [Home page](Home-Page) (`/`) as the first row.
- **Upcoming** became the tracking side of the Incoming page, and since v2.4.0 tracked releases show on [Discovery](Discovery)'s watchlist shelves and Home's Coming Up; downloads are on [Downloads](Searching-and-Downloading) (`/downloads`).
- **Library** stayed as the catalog browser, now at `/library`.

Old `/?zone=continue`, `/?zone=upcoming`, and `/?zone=library` URLs redirect automatically.

## Selecting and opening

Use keyboard or gamepad (see [Keyboard & Gamepad](Keyboard-and-Gamepad)) or click with a mouse. Selecting a card opens its detail panel; press Play (`p` / Start) from there to begin playback at the correct resume point (see [Playback](Playback)).

With a mouse, hovering a card also reveals a play button: clicking it starts playback immediately, at the correct resume point, without opening the detail panel. Clicking anywhere else on the card opens the detail panel. Collection tiles have no play button — open the collection and pick a film. The button can be turned off under [Settings → Preferences](Settings-Reference#preferences).

## Search and filters

The toolbar above the grid filters by title and by type. Press `Backspace` (or Y on the gamepad) to clear the active filter and return focus to the grid.

## Spoiler-free mode

If you'd rather not see episode titles, descriptions, or thumbnails for unwatched episodes, turn on **Settings → Preferences → Spoiler-free mode**. Hidden details reveal once you start watching the episode (or the season).

## Sidebar grouping

The sidebar groups Watch surfaces (Home, Library, [Discovery](Discovery), Watchlist, [Review](Review-Queue) while files wait on you, [Downloads](Searching-and-Downloading), Social, Apps) at the top and System surfaces (your profile, Status, Settings) at the bottom of the rail in a dimmer style. ([Watch History](Watch-History) has no sidebar entry — reach it from the Status page's Playback drill-in.) The split keeps the cinematic surfaces visually separate from the operator surfaces.

The sidebar is an icon-only rail. Pointing at an icon — or highlighting it with the keyboard or a controller — shows its name in a small label next to it. The person icon in the System group is the profile switcher; its label names the active profile. The entry for the page you are on is washed in its colour, and a small blue count on an entry means items are waiting for you there.

## Entry pages

Opening a TV series shows where you are in it at the top of the page: the Play button names the next episode by position (`Play S4E10` — never the title, so spoiler-free mode holds), and a progress line along the bottom edge of the artwork shows how far through the series you are. A series whose last episode you finished offers **Watch again**. [Playback](Playback#what-play-continues-from) says how the next episode is chosen. The description sits beside the play controls.

A series you're partway through opens on the season holding your next episode, scrolled to it — the block at the top stays pinned there as you scroll, so you can see where you are and what's next at the same time. A series you haven't started opens on the artwork with its first season expanded below. A series you have finished opens with every season collapsed.

Each header row shows the season and how much of it remains ("13 remaining", or a check once it's fully watched); click a season to expand or collapse it. Episodes are one-line rows — number, title, runtime, watched toggle. An episode you are at least a minute into shows as in progress, a watched one you are replaying included; its toggle then reads **Mark watched**, which drops the position and keeps the mark. Clicking a row plays it. The small chevron on a row reveals that episode's synopsis and thumbnail; **Show details** above the season list opens them for every row at once. Spoiler-free blurring applies there the same as anywhere else.

Episodes you don't have a file for appear as dim rows in their place, so a hole in a season is visible where the season is. A dim row with an air date in the future hasn't been broadcast yet. One that has aired is a gap you can close: click it and Media Centaur looks for that single episode, using whichever [planning mode](Searching-and-Downloading) you've set — it either finds the best release itself or lands you on the plan board to pick. If the file turned up since the page loaded, it tells you instead of starting a second search.

Once something is fetching an episode — whether you clicked it or release tracking went after it — the row says **Downloading** and stops being clickable, so you can't queue the same episode twice. Stop that download and the row goes back to being a gap you can click; let it finish and the episode becomes an ordinary row you can play.

At the end of the season list, **Download more of this show** opens the episode picker for the whole series, with the seasons you already own greyed out; the picker's **Download** performs your default planning mode (Settings → Acquisition → Download button). That's the way to pick up a season you don't have at all — those never appear in the episode list, which only shows what's on disk. It's there while something is still missing: a gap in a season you own, or a season the library holds none of. Once you have every episode of every season the show has, the link is gone. An episode that hasn't aired yet doesn't count as missing, and a series with no TMDB match shows the link either way, because there's no season count to check against.

Both need an indexer and a download client configured ([Prowlarr Integration](Prowlarr-Integration), [Download Clients](Download-Clients)); without them the dim rows are just markers. A season's episode list follows TMDB on its own — the app re-applies it whenever the show's record changes, and **Refresh from TMDB** in the show's Manage view asks right now.

Opening a movie collection shows one film at full size — the one you'd continue with — exactly as if you had opened that movie on its own: its artwork, synopsis, runtime, Play button, and its own **Cast** view. Below the play controls, a strip of posters covers the whole collection: a check marks films you've watched, a progress line marks the one you're partway through, and an announced-but-unreleased part appears as a muted tile with its release date. Clicking a poster switches the page to that film — it never starts playback; Play does that. The watched toggle next to Play applies to the film currently showing.

Opening a movie shows the essentials — artwork, Play, and the synopsis — with the cast one press away behind the **Cast** button. A movie you're partway through carries the same progress line along the bottom edge of the artwork a series does, and the facts line under it shows the time left ("29m left") in place of the release status. This applies to a collection's films too: the line shows the film currently on the page, while the poster strip below keeps the per-film marks.

[![Movie detail](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/library-detail-movie.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/library-detail-movie.png)

[![TV series detail](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/library-detail-tv.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/library-detail-tv.png)

Indie and public-domain content that TMDB doesn't carry episode stills for still renders cleanly — Media Centaur falls back to tasteful placeholder tiles that match the dark theme instead of broken-image boxes.

[![Indie TV detail](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/library-detail-tv-pioneer.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/library-detail-tv-pioneer.png)

From an entry's detail view, you can:

- **Play** — start playback with resume handled automatically.
- **Cast** — who's in it: the cast with photos, character names, and episode counts. For a series, the cast of the episode you'd get by pressing Play leads under that episode's heading (*Season 2, Episode 7*), with everyone else under *Other episodes* — both ordered by how many episodes each person appears in (with **Show more** for long-running series). Long casts get a filter box, kept beneath the series description so it stays at hand while you scroll the grid. Movies show the director and writers above the grid; the **Cast** button beside Play opens it, and **Overview** returns to the title page. Each card links to the person's TMDB page.
- **Manage** (the cog) — everything you'd do *to* a title rather than with it. The tools sit in one card at the top: **Delete all files** (with the total size it frees), **Rematch**, **Refresh from TMDB**, **Refresh artwork**, and the title's external IDs and internal ID. Below it, your files appear as one row per folder — name, file count, size, and a **Delete** for just that folder. Click a folder (or press right on it) to open its file list; each file shows its size, quality badges, and technical details probed from the file itself: resolution, video codec, audio format, and subtitle languages. Titles with only a few files open with those rows already visible. Deleting anything asks you to click the same button a second time to confirm — there's no pop-up. Existing libraries are probed once in the background after updating, so details may take a little while to fill in on a large library.
- **Mark watched** / **mark unwatched** — set an entry's state by hand. Either one discards a part-watched position. Neither changes which episode **Play** continues from in a series you have played episodes of; see [Playback](Playback#what-play-continues-from).
- **View identifiers** — the TMDB ID and any other linked external IDs.
- **Refresh artwork** — open the **Manage** view and click **Refresh artwork** to re-fetch this title's poster, backdrop, and logo from TMDB. Useful when a title is missing its image or grabbed the wrong one. (To refresh artwork for your whole library at once, use **Settings → Maintenance → Refresh image cache** instead.) Requires a working TMDB connection; if the title isn't matched to TMDB yet, use **Rematch** first.
- **Refresh from TMDB** — in the **Manage** view, asks TMDB about this title again right now — its release dates, episodes and details — instead of waiting for the next scheduled check (see [Release Tracking](Release-Tracking)). One request; the page says whether anything changed. Requires a working TMDB connection and a TMDB match.

## Real-time updates

Everything the backend does is pushed to the UI live. New file detected, metadata fetched, artwork downloaded, playback started on another client — all appear in real time, no refresh needed.

## Related

- [Home Page](Home-Page) — the cinematic landing that surfaces Continue Watching and Recently Added.
- [Playback](Playback) — what happens when you hit Play.
- [Keyboard & Gamepad](Keyboard-and-Gamepad) — full input reference.
- [Review Queue](Review-Queue) — files that couldn't be matched confidently.
