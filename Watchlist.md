# Watchlist

The **Watchlist** is a tab of the Discovery page (`/discovery/watchlist`), alongside **Recommendations** (what your friends recommend) and **Friends** (who you follow, and what they watch and track) — see [Social](Social). It holds the titles you want to watch, whether or not your library already has them, and it is where you arm [Release Tracking](Release-Tracking).

You put titles on the list and you take them off; nothing else does. Adding one costs nothing — no search, no download, no release calendar. Arming is a second, deliberate act.

Discovery is an early preview and may still change shape, so its sidebar entry is off by default — turn on **Discovery** under [Settings → Preferences](Settings-Reference#preferences) to add it to the sidebar's Watch group. The page stays reachable at `/discovery/watchlist`, and the bookmark controls work either way.

## Saving a title

- **From a search** — click a result row in [media search](Searching-and-Downloading#the-search-box) to open the title, then set **Tracking** to **List**. A row already on your list says **On your list**; one your library has says **In library**.
- **From a title's page** — movie and TV series pages have the same bookmark in the row of controls next to Cast and Manage.
- **From Recommendations or a Friends card** — open a friend's title and set **List** (or higher); the row keeps who it came from.

The bookmark works the bottom of the ladder only: it saves a title at **List** and removes one that is still at **List**. Once you have set a title to **Follow** or above, the bookmark reads as a marker and the Tracking control below is where you change it — a single click should not delete a release calendar you asked for.

A saved title keeps its name, year, poster and synopsis from the moment you saved it, so the list renders even when TMDB is unreachable.

Titles you already own can stay on the list — owning something is not the same as having watched it — and any row can be removed at any time. Nothing is removed for you.

## The Watchlist tab

Each row shows the poster, title and synopsis — with a pennant flying from the right edge for each thing a friend did with it: recommended, watched, tracking (see [Social](Social#where-a-friends-activity-shows)) — and quiet markers after the type and year: the library or acquisition state (**In library**, **Planning**, **Downloading**, **Needs review**), the tracking level when the title is being followed, and the next release date when it has one. The whole row is the control: click it to open the title.

Rows show the level; they never set it. Every verb lives in the title view.

## Tracking

Open a title and the **Tracking** control decides what Media Centaur does about it. There is one control and one setting — saving a title and following its releases are the same decision at different strengths.

| Setting | What happens |
|---|---|
| **Ignore** | Friends' recommendations of the title stay off the **Recommendations** tab. Not on your list; nothing is watched for |
| **Off** | Nothing. The title is not on your list at all |
| **List** | On your list. No release calendar is kept and nothing is grabbed |
| **Follow** | New releases appear under **Coming up**; nothing is downloaded |
| **Ask** | A release drops and a draft plan parks on [Downloads](Searching-and-Downloading#download-plans) for you to approve |
| **Grab** | A release drops and it is downloaded |
| **Default** | Follows the global setting at **Settings → Acquisition → Auto-acquisition defaults**, and changes when you change it. The segment names what that is right now — *Default · Grab* |

Three things are worth knowing:

- **Off deletes.** Setting a title to Off removes it from your list along with the release calendar Media Centaur was keeping for it. There is no "off but remembered" state, because nothing can turn tracking on again except you.
- **Nothing sets this but you.** Adding a series to your library does not start following it, and neither does downloading one. The only things that put a title on this ladder are this control, *Download all and track* in the download menu, *Also grab future episodes* and *Watch for releases* in the episode picker, and *Track these* on a plan's missing units — each of which says so.
- **Deleting a series from your library does not change its setting.** Losing the files says nothing about whether you still want new episodes. Set it to Off when you are done with it.

With no [Prowlarr](Prowlarr-Integration) configured, **Ask** and **Grab** have nothing to act on; the setting still records what you want, and the first healthy pass plans the backlog.

## Opening a title

A row opens a detail view with the title's backdrop and logo, its type, year, runtime or season count, then the synopsis, director, rating and genres — the same facts a title in your library shows. What your friends did with it flies as [pennants](Social#where-a-friends-activity-shows) on the backdrop's right edge; a friend's note, when there is one, leads the body under their name. Below the facts: the tracking control, and beneath it — once the title is followed — the next release, the release list, and recent activity. The control stays where it is when you change it; what it produces appears below.

Titles your library already has open in the [Library](Browsing-Your-Library) instead, and carry the same release timeline and tracking control there.

The primary action matches the title's state:

| Action | When | What it does |
|---|---|---|
| **Download** | The title is out, and [Prowlarr and a download client](Prowlarr-Integration) pass their connection tests | Searches for a release and, when a good one is found, starts the download by itself — see below |
| **In library** | Your library already has the title with playable files | Opens it in the [Library](Browsing-Your-Library) |
| **Needs review** | A download plan for the title is waiting on you | Takes you to [Downloads](Searching-and-Downloading#download-plans) to approve or discard it |

A title that isn't out yet, or has no indexer to search, offers no primary action — set its tracking to **Follow** or higher instead and it arrives on its own.

For a series, **Download** means season 1. The chevron next to it offers two more:

| Entry | What it does |
|---|---|
| **Download all** | Every aired episode not already in your library. Nothing else — it says nothing about episodes still to come |
| **Download all and track** | The same download, and sets the show to **Follow**, so new episodes arrive on their own |

Adding and removing from your list are settings on the Tracking control now, not separate buttons — **List** puts a title on your list, **Off** takes it off and stops anything Media Centaur was doing about it. Recommending a title to your friends happens on its page in the Library — see [Social](Social#recommending-a-title).

## What happens after Download

The view closes and a search starts in the background. A clean result — every wanted episode, or the movie, found at your quality preference — starts the download without asking. Anything that needs a decision (a missing episode, only lower-quality releases, a title already being downloaded) parks as a draft on [Downloads](Searching-and-Downloading#download-plans), the row reads **Needs review**, and the **Incoming** entry in the sidebar shows how many are waiting. Rows update on their own as the search runs and when the file lands.

## Related

- **[Release Tracking](Release-Tracking)** — the Coming up schedule and automatic grabs.
- **[Social](Social)** — the Recommendations and Friends tabs of the same page.
- **[Searching & Downloading](Searching-and-Downloading)** — media search, download plans.
