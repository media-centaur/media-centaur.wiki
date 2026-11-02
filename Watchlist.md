# Watchlist

The **Watchlist** holds the titles you want to watch, whether or not your library already has them, and it is where you arm [Release Tracking](Release-Tracking). It is drawn on [Discovery](Discovery) (`/discovery`) by release stage — the **Out Now** shelf for what can be watched at home now, and the **Watchlist** row at the foot of the page for what is still **In Theaters** or **Coming Up**. A movie leaves the list on its own when it arrives in your library; turn off **Take arrived movies off your watchlist** in [Settings → Library](Settings-Reference#library) to keep it there.

You put titles on the list and you take them off; nothing else does. Adding one costs nothing — no search, no download, no release calendar. Arming is a second, deliberate act.

## Saving a title

Open the title and press the bookmark next to **Download** — outline when the title is not on your list, filled when it is. That is the only thing a title not on your list offers; the tracking switches appear once it is on the list, so listing a title and tracking its releases are two acts, in that order.

- **From a search** — type the title into the box at the top of [Discovery](Discovery) and click the result to open it. A row already on your list says **On your list**; one your library has says **In library**.
- **From a Discovery shelf** — hover a poster on New Releases or Reviewed by Friends and press the bookmark on its toolbar, or press **Add to watchlist** on the hero.
- **From a title's page in the library** — the same bookmark sits in the row of controls next to Cast and Manage.
- **From the Feed or a Friends card** — open a friend's title; the row keeps who it came from. The Feed row's own **List** does the same in one click.

The bookmark takes a title off your list at any point — one click. That also stops tracking and auto-grab for it; the title's page stays open, so a second press puts it back and the calendar is fetched again.

A saved title keeps its name, year, poster and synopsis from the moment you saved it, so the list renders even when TMDB is unreachable.

Titles you already own can stay on the list — owning something is not the same as having watched it — and any row can be removed at any time. Nothing is removed for you.

## On Discovery

Your list is split by where each title is in its release:

| Shelf | What's on it |
|---|---|
| **Out Now** | Listed titles that can be watched at home now — a movie with a digital or disc release, a series whose first episode has aired. The first shelf on the page, because these are the ones you can act on |
| **Watchlist** · In Theaters | Listed movies still in cinemas; the tile carries the opening date |
| **Watchlist** · Coming Up | Listed titles with no home release yet; the tile carries the release month |

Each poster shows a quiet marker at its foot — the library or acquisition state (**In library**, **Planning**, **Downloading**, **Needs review**) or **Tracking** / **Auto-grab** when a switch is on — and a small pill with a glyph for each thing a friend did with it (see [Social](Social#where-a-friends-activity-shows)). Hover a poster for its toolbar: the bookmark, **Download** and **Ignore**. A title stays on these shelves until it is in your library or off your list; a tracked title's exact next release and its status are on the title's page, in the release dates beside the two switches — see [Release Tracking](Release-Tracking#where-it-appears).

Every poster opens the title. The shelves show the state; every verb lives in the title view or on the toolbar.

## Tracking

Once a title is on your list, its view shows two switches below the details.

| Switch | What it does |
|---|---|
| **Track release dates** | Keeps the title's release calendar — a movie's theatrical, digital and disc dates, or a series' upcoming episodes — and shows its next release on the title's page and on Home's Coming Up. Shown only while a release is still ahead — a movie that is already out has nothing to track |
| **Auto-grab** | When a release drops, Media Centaur plans it. Whether the plan downloads without asking or waits for your approval on Downloads is your Download button default under **Settings → Acquisition** — the same choice a manual download uses. Turning Auto-grab on keeps Track release dates on |

- **Nothing sets this but you.** Adding a series to your library does not start tracking it, and neither does downloading one — not from this view, not from the episode picker, not from a plan's missing episodes. Only these switches do, and they appear once the title is on your list.
- **A movie already in your library is complete** and shows no switches.
- **Deleting a series from your library does not change its switches.** Losing the files says nothing about whether you still want new episodes. Remove it from your list when you are done with it.

With no [Prowlarr](Prowlarr-Integration) configured, Auto-grab has nothing to act on; the switch still records what you want, and the first healthy pass plans the backlog.

## Opening a title

A poster opens the title's view — the same one the [Library](Browsing-Your-Library) opens — with its backdrop and logo, its type, year, runtime or season count, and the synopsis. A title your library has shows **Play** and its seasons or Cast there; one it doesn't shows **Download** in Play's place. What your friends did with it shows in the [capsule](Social#where-a-friends-activity-shows) at the top right of the picture; press it to see who. A friend's review, when you opened the title from it, leads the body under their name. Below the facts, one card: what TMDB knows of the title's dates — a movie's theaters, digital and disc dates, or a series' next episodes — beside the two switches. The dates read out as soon as TMDB has any; a title not yet on your list shows them too.

The primary action matches the title's state:

| Action | When | What it does |
|---|---|---|
| **Download** | The title is out, and [Prowlarr and a download client](Prowlarr-Integration) pass their connection tests | Performs your default planning mode — see below |
| **In library** | Your library already has the title with playable files | The title's view shows **Play**, its seasons, Cast and Manage — the same view as in the [Library](Browsing-Your-Library) |
| **Needs review** | A download plan for the title is waiting on you | Takes you to [Downloads](Searching-and-Downloading#download-plans) to approve or discard it |

A title that isn't out yet, or has no indexer to search, offers no primary action — turn on **Auto-grab** instead and it arrives on its own, or **Track release dates** to follow its next release.

For a series, **Download** covers **Season 1** unless the select beside it says **All seasons** — every aired episode not already in your library — or **Choose episodes**, which opens the episode picker on Downloads so you tick exactly what you want; its own **Download** button then does what this one would have. None of them says anything about episodes still to come: new episodes are the switches' business, and a download never changes them.

Adding and removing from your list is the bookmark — it puts a title on your list, and takes it off along with anything Media Centaur was doing about it. Reviewing a title for your friends happens on its page — see [Social](Social#reviewing-a-title).

## What happens after Download

**Download** performs your default planning mode. With *Manually select release* (the default) the view closes and you land on the plan's board on Downloads, where you watch the search, swap releases, exclude episodes, and approve. With *Auto-select best release* the view closes, a search starts in the background, the sidebar's **Downloads** entry opens on Activity until you pick another tab there, and a clean result — every wanted episode, or the movie, found at your quality preference — starts the download without asking; anything that needs a decision parks as a draft on [Downloads](Searching-and-Downloading#download-plans), the tile reads **Needs review**, and the **Downloads** entry in the sidebar shows how many are waiting. The chevron beside **Download** offers the other mode for this one download. On a series, the select beside the button chooses **Season 1**, **All seasons** or **Choose episodes**; the picker that last one opens carries the same split button, its main segment performing the mode you pressed Download with and its chevron offering the other. The shelves update on their own as the search runs and when the file lands. Set the default under Settings → Acquisition → Download button.

If the plan finds nothing at all — most often a movie still in theaters, which the board's verdict says outright with the dates TMDB knows — the board's footer offers **Add to watchlist**, and **Track release dates** from there follows the release date.

## Related

- **[Discovery](Discovery)** — the page that draws the list, by release stage.
- **[Release Tracking](Release-Tracking)** — the next release and automatic grabs.
- **[Social](Social)** — the Social page's Feed and Friends tabs.
- **[Searching & Downloading](Searching-and-Downloading)** — the Downloads page: release search, download plans.
