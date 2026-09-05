# Watchlist

The **Watchlist** is a tab of the Discovery page (`/discovery/watchlist`), alongside **Recommendations** (what your friends recommend) and **Friends** (who you follow, and what they watch and track) — see [Social](Social). It holds titles you want to watch but haven't acted on yet — saved with a bookmark from a search or from a title's page, whether or not the title is in your library. Saving is intent only: nothing is searched or downloaded until you act on a row.

Discovery is an early preview and may still change shape, so its sidebar entry is off by default — turn on **Discovery** under [Settings → Preferences](Settings-Reference#preferences) to add it to the sidebar's Watch group. The page stays reachable at `/discovery/watchlist`, and the bookmark controls work either way.

## Saving a title

- **From a search** — every result row in [media search](Searching-and-Downloading#the-search-box) carries a bookmark. Click it to save the title; the bookmark fills. Click it again to remove. Rows for titles your library already has carry a quiet **In library** marker.
- **From a title's page** — movie and TV series pages have the same bookmark in the row of controls next to Cast and Manage. Filled means on the watchlist; press again to take it off.
- **From Recommendations or a Friends card** — **Add to watchlist** on a friend's title saves it, and the row keeps who it came from.

A saved title keeps its name, year, poster, and synopsis from the moment you saved it, so the list renders even when TMDB is unreachable.

## The Watchlist tab

Each row shows the poster, title, and synopsis — with a friend's pennant flying from the right edge when they recommended it (see [Social](Social#where-a-recommendation-shows)), and a state marker when something is happening to it (**Planning**, **Downloading**, **Needs review**, or **In library**). The whole row is the control: click it to open the title.

## Opening a title

A row opens a detail view with the title's backdrop and logo, synopsis, director, rating, genres and top cast — the same facts a title in your library shows — and, for a title opened from Recommendations or a Friends card, who did what and a recommendation's note. The primary action matches the title's state:

| Action | When | What it does |
|---|---|---|
| **Download** | The title is out, and [Prowlarr and a download client](Prowlarr-Integration) pass their connection tests | Searches for a release and, when a good one is found, starts the download by itself — see below |
| **Track release** | The title isn't out yet — or no indexer is configured | Hands it to [Release Tracking](Release-Tracking), which watches indexers and grabs it when it appears |
| **In library** | Your library already has the title with playable files | Opens it in the [Library](Browsing-Your-Library) |
| **Needs review** | A download plan for the title is waiting on you | Takes you to [Downloads](Searching-and-Downloading#download-plans) to approve or discard it |

For a series, **Download** means season 1. The chevron next to it offers **Download all** — every aired episode not already in your library — which also starts following the show, so new episodes arrive on their own.

**Add to watchlist** is the secondary action; once saved it reads **On watchlist** and a quiet **Remove from watchlist** appears. Removal is deletion, so save it again any time. Recommending a title to your friends happens on its page in the Library — see [Social](Social#recommending-a-title).

## What happens after Download

The view closes and a search starts in the background. A clean result — every wanted episode, or the movie, found at your quality preference — starts the download without asking. Anything that needs a decision (a missing episode, only lower-quality releases, a title already being downloaded) parks as a draft on [Downloads](Searching-and-Downloading#download-plans), the row reads **Needs review**, and the **Incoming** entry in the sidebar shows how many are waiting. Rows update on their own as the search runs and when the file lands.

## Related

- **[Social](Social)** — the Recommendations and Friends tabs of the same page.
- **[Searching & Downloading](Searching-and-Downloading)** — media search, download plans.
- **[Release Tracking](Release-Tracking)** — automatic grabs for tracked titles.
