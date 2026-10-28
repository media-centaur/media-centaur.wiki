# Home page

The Home page (`/`) is your cinematic landing — the first thing you see when you open Media Centaur. It's an assembled page that brings together what you're watching, what's coming, and what's new, instead of dropping you into a flat catalog.

[![Home page](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/home.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/home.png)

## What's on it

Top to bottom:

1. **Hero** — one large rotating featured title, with backdrop, year, runtime, genre, overview, and Play / Details actions. The hero rotates day-by-day so it's stable while you're browsing but fresh tomorrow.
2. **Continue Watching** — backdrop cards for the titles the active [profile](Profiles) has in progress, with progress bars; what another profile is partway through does not appear. Hover a card and click the play button to resume immediately; clicking the card itself opens the title's page. A film that belongs to a [collection](Browsing-Your-Library#movies-that-belong-to-tmdb-collections) appears as the film itself, with its own progress bar; clicking it opens the collection page with that film already showing. *See all →* goes to [Library](Browsing-Your-Library) sorted by recently watched.
3. **Recently Added** — newest titles in your library, as posters. *See all →* goes to [Library](Browsing-Your-Library).

With a mouse, hover Continue Watching or Recently Added to show an arrow at each end; a press slides the row along by a screenful, and an arrow disappears once that end is reached. Shift+wheel and a trackpad swipe slide a row too.
4. **Coming Up** — a digest of tracked releases landing soon. Each card shows when, what, and a live acquisition badge: **Completed** (in library), **Downloading**, **Watching** (aired — release tracking grabs it when a release appears), or **Searching**. Episodes read **Tonight** on their air date; movies read **Today**. A movie's theatrical date is labeled **In theaters** — that date is informational only, and downloading starts when a home release arrives. *See all →* goes to [Incoming](Release-Tracking).

Each row hides itself when there's nothing to show. When the whole page is empty it names the reason, because the three are not the same and take different actions:

- **No media directory yet** — offers **Add a media directory**, which opens Settings › Library, and a link to the guide.
- **Import in progress** — says how many files are left. Titles appear as they are identified; there's nothing to do but wait.
- **Directories set, nothing found** — offers **Scan media directories** on the spot.

## How it relates to other pages

Home is the **only assembled** surface in the app. Every other page does one thing well:

| Page | Does |
|---|---|
| [Library](Browsing-Your-Library) | Catalog browse (filters, sort, type tabs) |
| [Watchlist](Watchlist) | Titles saved for later — download, track, or open them when you're ready |
| [Incoming](Release-Tracking) | Everything arriving: search to add or plan, tracked releases coming up, live downloads, what recently landed |
| [Watch History](Watch-History) | Stats + heatmap + activity log |
| Status, Review, Settings | Operator surfaces |

Think of Home as the Netflix-style front door, and the other Watch pages as the focused tools you reach for when you know what you want to do.

## Sidebar grouping

The sidebar splits links into two groups:

- **Watch** — Home, Library, Watchlist, Incoming (the surfaces for using your library)
- **System** — your profile (with more than one), Status, Review, Settings (the operator surfaces, dimmer and pinned to the bottom of the rail)

This visual split makes it clear which side of the app you're on at a glance. The entry for the page you are on is washed in its colour. A small blue count on an entry means items are waiting for you there; the red dot on **Status** alone means something is wrong right now.

## Old URLs

Bookmarks pointing at old URLs still work — they redirect:

| Old | New |
|---|---|
| `/?zone=continue` | `/` (Home) |
| `/?zone=library` | `/library` |
| `/?zone=upcoming` | `/incoming` |
| `/upcoming`, `/download` | `/incoming` |

As of v1.8.0, `/upcoming` and `/download` no longer redirect and return not found. Update any bookmark to `/incoming`.

## Related

- [Browsing Your Library](Browsing-Your-Library)
- [Release Tracking](Release-Tracking)
- [Watch History](Watch-History)
