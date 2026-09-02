# Watchlist

The **Watchlist** is a tab of the Discovery page (`/discovery/watchlist`), alongside the **Feed** of what your friends recommended and the **Friends** tab where you set that up — see [Friends & Recommendations](Friends-and-Recommendations). It holds titles you want to watch but haven't acted on yet — saved with a bookmark from a search or from a title's page, whether or not the title is in your library. Saving is intent only: nothing is searched or downloaded until you act on a row.

Discovery is an early preview and may still change shape, so its sidebar entry is off by default — turn on **Discovery** under [Settings → Preferences](Settings-Reference#preferences) to add it to the sidebar's Watch group. The page stays reachable at `/discovery/watchlist`, and the bookmark controls work either way.

## Saving a title

- **From a search** — every result row in [media search](Searching-and-Downloading#the-search-box) carries a bookmark. Click it to save the title; the bookmark fills. Click it again to remove. Rows for titles your library already has carry a quiet **In library** marker.
- **From a title's page** — movie and TV series pages have the same bookmark in the row of controls next to Cast and Manage. Filled means on the watchlist; press again to take it off.
- **From the Feed** — **Add to watchlist** on a friend's recommendation saves it, and the row keeps who recommended it.

A saved title keeps its name, year, poster, and synopsis from the moment you saved it, so the list renders even when TMDB is unreachable.

## The Watchlist tab

Each row shows the poster, title, and synopsis — with a quiet *from <name>* marker when the title came from a friend's recommendation — plus one action matched to the title's state:

| Action | When | What it does |
|---|---|---|
| **Download** | The title is out, and [Prowlarr and a download client](Prowlarr-Integration) pass their connection tests | Opens a [download plan](Searching-and-Downloading#download-plans) to steer and approve |
| **Track release** | The title isn't out yet — or no indexer is configured | Hands it to [Release Tracking](Release-Tracking), which watches indexers and grabs it when it appears |
| **In library** | Your library already has the title with playable files | Opens it in the [Library](Browsing-Your-Library) |

**Recommend** on every row sends the title to your friends — see [Friends & Recommendations](Friends-and-Recommendations#recommending-a-title). **Remove** takes the title off the list — removal is deletion, so save it again any time.

Rows update on their own: when a download completes and the title lands in your library, its action flips to **In library** without a reload.

## Related

- **[Friends & Recommendations](Friends-and-Recommendations)** — the Feed and Friends tabs of the same page.
- **[Searching & Downloading](Searching-and-Downloading)** — media search, download plans.
- **[Release Tracking](Release-Tracking)** — automatic grabs for tracked titles.
