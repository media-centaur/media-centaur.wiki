# Watchlist

The **Watchlist** is a tab of the Discovery page (`/discovery/watchlist`), alongside **Recommendations** (what your friends recommend) and **Friends** (who you follow, and what they watch and track) — see [Social](Social). It holds the titles you want to watch, whether or not your library already has them, and it is where you arm [Release Tracking](Release-Tracking).

You put titles on the list and you take them off; nothing else does. Adding one costs nothing — no search, no download, no release calendar. Arming is a second, deliberate act.

Discovery is an early preview and may still change shape, so its sidebar entry is off by default — turn on **Discovery** under [Settings → Preferences](Settings-Reference#preferences) to add it to the sidebar's Watch group. The page stays reachable at `/discovery/watchlist`, and the bookmark controls work either way.

## Saving a title

- **From a search** — every result row in [media search](Searching-and-Downloading#the-search-box) carries a bookmark. Click it to save the title; the bookmark fills. Click it again to remove. Rows for titles your library already has carry a quiet **In library** marker.
- **From a title's page** — movie and TV series pages have the same bookmark in the row of controls next to Cast and Manage.
- **From Recommendations or a Friends card** — **Add to watchlist** on a friend's title saves it, and the row keeps who it came from.

A saved title keeps its name, year, poster and synopsis from the moment you saved it, so the list renders even when TMDB is unreachable.

Titles you already own can stay on the list — owning something is not the same as having watched it — and any row can be removed at any time. Nothing is removed for you.

## The Watchlist tab

Each row shows the poster, title and synopsis — with a friend's pennant flying from the right edge when they recommended it (see [Social](Social#where-a-recommendation-shows)), and quiet markers after the type and year: the library or acquisition state (**In library**, **Planning**, **Downloading**, **Needs review**), the tracking mode when the title is tracked, and the next release date when it has one. The whole row is the control: click it to open the title.

Rows show the mode; they never set it. Every verb lives in the title view.

## Tracking modes

Open a row and the **Tracking** control decides what Media Centaur does about the title. Choosing anything above **Off** starts tracking it, and puts it on your watchlist if it isn't there yet — the control says so before you press it.

| Mode | What happens |
|---|---|
| **Off** | Nothing. The title stays on your list; no release calendar is kept and nothing is grabbed |
| **Watch** | New releases appear under **Coming up**; nothing is downloaded |
| **Ask** | A release drops and a draft plan parks on [Downloads](Searching-and-Downloading#download-plans) for you to approve |
| **Grab** | A release drops and it is downloaded |
| **Default** | Follows the global setting at **Settings → Acquisition → Auto-acquisition defaults**, and changes when you change it |

Two rules are worth knowing:

- **Arming never inherits your global default.** A watchlist entry you arm starts at **Watch**. Putting something on a list should not start a download. A series Media Centaur picks up on its own, because you own it, starts at **Default**.
- **Off is remembered.** Turn tracking off for a title and it stays off — through deleting it from your library, re-acquiring it later, or taking it off the watchlist and putting it back. Nothing but you turns it back on.

With no [Prowlarr](Prowlarr-Integration) configured, **Ask** and **Grab** have nothing to act on; the modes still record what you want, and the first healthy pass plans the backlog.

## Opening a title

A row opens a detail view with the title's backdrop and logo, synopsis, director, rating, genres and top cast — the same facts a title in your library shows — and, for a title opened from Recommendations or a Friends card, who did what and a recommendation's note. Below that: the next release, the tracking control, and recent activity.

Titles your library already has open in the [Library](Browsing-Your-Library) instead, and carry the same release timeline and tracking control there.

The primary action matches the title's state:

| Action | When | What it does |
|---|---|---|
| **Download** | The title is out, and [Prowlarr and a download client](Prowlarr-Integration) pass their connection tests | Searches for a release and, when a good one is found, starts the download by itself — see below |
| **In library** | Your library already has the title with playable files | Opens it in the [Library](Browsing-Your-Library) |
| **Needs review** | A download plan for the title is waiting on you | Takes you to [Downloads](Searching-and-Downloading#download-plans) to approve or discard it |

A title that isn't out yet, or has no indexer to search, offers no primary action — set a tracking mode instead and it arrives on its own.

For a series, **Download** means season 1. The chevron next to it offers **Download all** — every aired episode not already in your library — which also starts tracking the show, so new episodes arrive on their own.

**Add to watchlist** is the secondary action; once saved it reads **On watchlist** and a quiet **Remove from watchlist** appears. Removing a title is unrelated to its tracking mode: it deletes the list entry, and stops tracking only if nothing else was keeping it — see [Release Tracking](Release-Tracking#what-gets-tracked-and-why-it-stops). Recommending a title to your friends happens on its page in the Library — see [Social](Social#recommending-a-title).

## What happens after Download

The view closes and a search starts in the background. A clean result — every wanted episode, or the movie, found at your quality preference — starts the download without asking. Anything that needs a decision (a missing episode, only lower-quality releases, a title already being downloaded) parks as a draft on [Downloads](Searching-and-Downloading#download-plans), the row reads **Needs review**, and the **Incoming** entry in the sidebar shows how many are waiting. Rows update on their own as the search runs and when the file lands.

## Related

- **[Release Tracking](Release-Tracking)** — the Coming up schedule and automatic grabs.
- **[Social](Social)** — the Recommendations and Friends tabs of the same page.
- **[Searching & Downloading](Searching-and-Downloading)** — media search, download plans.
