# Home page

The Home page (`/`) is your cinematic landing — the first thing you see when you open Media Centaur. It's an assembled page that brings together what you're watching, what's coming, and what's new, instead of dropping you into a flat catalog.

[![Home page](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/home.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/home.png)

## What's on it

Top to bottom:

1. **Hero** — one large rotating featured title, with backdrop, year, runtime, genre, overview, and Play / Details actions. The hero rotates day-by-day so it's stable while you're browsing but fresh tomorrow.
2. **Continue Watching** — backdrop cards for the titles the active [profile](Profiles) has in progress, with progress bars; what another profile is partway through does not appear. A series is listed from the first episode you finish, mark watched or watch for at least a minute, until you finish its last episode; rewatching a series lists it again. A movie is listed while you are at least a minute into it, and leaves when you finish it or mark it watched. A series you have only marked by hand comes last. Hover a card and click the play button to resume immediately; clicking the card itself opens the title's page. A film that belongs to a [collection](Browsing-Your-Library#movies-that-belong-to-tmdb-collections) appears as the film itself, with its own progress bar; clicking it opens the collection page with that film already showing. *See all →* goes to [Library](Browsing-Your-Library) sorted by recently watched.
3. **Recently Added** — newest titles in your library, as posters. *See all →* goes to [Library](Browsing-Your-Library).

With a mouse, hover Continue Watching or Recently Added to show an arrow at each end; a press slides the row along by a screenful, and an arrow disappears once that end is reached. Shift+wheel and a trackpad swipe slide a row too.
4. **Coming Up** — tracked releases landing in the next three months, up to seven titles: the soonest in a large tile, the rest in columns of three that scroll right. Each tile shows when, what, and a live acquisition badge: **Completed** (in library), **Downloading**, **Watching** (aired — release tracking grabs it when a release appears), or **Searching**. Episodes read **Tonight** on their air date; movies read **Today**. A movie's theatrical date is labeled **In theaters** — that date is informational only, and downloading starts when a home release arrives. **See all** at the end of the row, and *See all →* above it, open the [Watchlist](Watchlist) page, where every tracked title is listed. A tile whose title is not in your library opens the title's page in place.

Each row hides itself when there's nothing to show. When the whole page is empty it names the reason, because the three are not the same and take different actions:

- **No media directory yet** — offers **Add a media directory**, which opens Settings › Library, and a link to the guide.
- **Import in progress** — says how many files are left. Titles appear as they are identified; there's nothing to do but wait.
- **Directories set, nothing found** — offers **Scan media directories** on the spot.

## How it relates to other pages

Home is one of the app's two **assembled** pages. A title's life in Media Centaur has three stages — *choose*, *get*, *watch* — and each has a page: [Search](Search) is where you choose what you do not own yet, [Downloads](Searching-and-Downloading) is where it is fetched, and Home is where you watch what you own. The other pages each do one thing well:

| Page | Does |
|---|---|
| [Library](Browsing-Your-Library) | Catalog browse (filters, sort, type tabs) |
| [Search](Search) | New releases, friends' reviews and your [Watchlist](Watchlist) by release stage, with title search — built like Home |
| [Downloads](Searching-and-Downloading) | Release search, download plans, live downloads, what recently landed |
| [Watch History](Watch-History) | Stats + heatmap + activity log |
| Status, Review, Settings | Operator surfaces |

Think of Home as the Netflix-style front door, Search as the same front door for what you do not have yet, and the other Watch pages as the focused tools you reach for when you know what you want to do.

## Sidebar grouping

The sidebar splits links into two groups:

- **Watch** — Home, Library, Watchlist, Search, Apps, Social (the surfaces for using your library)
- **System** — Review (while files wait on you), Downloads, your profile (with more than one), Status, Settings, pinned to the bottom of the rail; Review and Downloads at full weight, the rest dimmer

This visual split makes it clear which side of the app you're on at a glance. The entry for the page you are on is washed in its colour. A small blue count on an entry means items are waiting for you there; the red dot on **Status** alone means something is wrong right now.

## Old URLs

Bookmarks pointing at old URLs still work — they redirect:

| Old | New |
|---|---|
| `/?zone=continue` | `/` (Home) |
| `/?zone=library` | `/library` |

As of v1.8.0, `/upcoming` and `/download` no longer redirect and return not found. As of v2.4.0, neither does `/incoming` — the page is [Downloads](Searching-and-Downloading) at `/downloads`, and the watchlist it carried is on [Search](Search); `/?zone=upcoming` no longer redirects either. Update bookmarks to the new pages.

## Related

- [Browsing Your Library](Browsing-Your-Library)
- [Release Tracking](Release-Tracking)
- [Watch History](Watch-History)
