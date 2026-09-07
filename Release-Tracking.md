# Release Tracking

Release Tracking is Media Centaur's "what's coming" feature. It periodically checks TMDB for upcoming movies and new TV seasons tied to the shows in your library, and surfaces them in the UI before you notice they've dropped.

## What gets tracked, and why it stops

A title is tracked while there is a reason to track it. There are two, and they behave differently:

- **You own it.** New TV seasons for any series in your library, and upcoming movies linked to a movie series you own, are followed automatically. This is Media Centaur's default, so it goes away when the reason does: delete the series from your library and tracking stops.
- **You armed it.** Setting a tracking mode from the [Watchlist](Watchlist#tracking-modes) is your decision, so it outlives the library. Delete an armed series and it keeps its place on your watchlist and the mode you set; new seasons still arrive. Take it off the watchlist to stop it.

Turning a title's tracking **Off** is remembered whatever else happens to it — deleting it, re-acquiring it, taking it off the watchlist and putting it back. Nothing but you turns it back on.

**Release dates** are as TMDB knows them — which sometimes shift; tracking updates automatically.

## Where it appears

Tracked titles with a dated release fill the **Coming up** tab on the [Incoming](Searching-and-Downloading) page (`/incoming`, in the sidebar's Watch group). One row per title, nearest first, carrying its next release: a date that gets more explicit with distance (Tonight → Tue → Fri Jul 17 → Aug 6) and a status pill. A whole season dropping on one day collapses into one "all N episodes at once" row. Past the first six titles the list caps — **Show all N** grows it in place.

Titles TMDB hasn't dated yet — a show on hiatus, a movie with no announced date — do not appear here. Coming up is the schedule, and they have nothing to schedule. They are on your [Watchlist](Watchlist), or in your [Library](Browsing-Your-Library), with their tracking mode on the row.

A release that has already come out and is still missing stays on Coming up for as long as Media Centaur is searching for it — the date reads as how long ago it came out ("5 days ago", "May 1998") and the pill reads **Searching**. That includes old gaps in a series you own: an owned series is tracked, and in Global or Grab mode every episode it is missing is wanted. If you do not want those searched for, open the row and set the title's tracking mode to Watch or Off; the row leaves the shelf when the searching stops. A release that landed stays for a week as a **Landed** row, then it is the History tab's.

The status pills:

| Pill | Meaning |
|---|---|
| **Landed** | You already have it |
| **In pursuit** | Released and being grabbed now — click the pill to jump to the live download lower on the page |
| **Will grab** | A future release that will be grabbed automatically the moment it appears — shown only when a grab will genuinely fire |
| **Tracked** | Dated, but won't auto-grab (auto-grab is off for it, or Prowlarr isn't configured) |
| **In theaters** | A movie's theatrical date, shown for anticipation; Media Centaur doesn't grab theatrical releases — it waits for the digital one |

Click any row to open the title — the next release up top, its full release timeline, the tracking control, and recent activity. It has its own URL (`/incoming?title=…`), so refresh and back/forward keep it open or closed as you left it. Titles your library already has open in the [Library](Browsing-Your-Library) instead, and carry the same timeline and control there.

A movie with both a digital and a physical date grabs **once**. In the timeline the earliest date shows **Will grab**; the later one reads **Grabs if still missing** — it only comes into play if the earlier grab turned up nothing by the time it arrives.

Older bookmarks pointing at `/?zone=upcoming` redirect to `/incoming`. A bookmark to `/upcoming` no longer does as of v1.8.0 — point it at `/incoming`.

## Tuning the schedule

Tracking is enabled by default. Adjust how often Media Centaur refreshes from TMDB at **Settings → Acquisition → Release tracking → Refresh interval (hours)** (default 6). Smaller numbers mean fresher data and more TMDB calls; larger numbers mean less network traffic.

## Starting and stopping

Tracking starts on its own for a series you own, or for a movie added to a movie series you own.

To track anything else — an upcoming movie, a show you don't have — open it and set a tracking mode. That is the same act as putting it on your [Watchlist](Watchlist), and Media Centaur says so before you press it: your list and the titles it watches for are one record. Reach a title from the Incoming search box, from the Discovery page, or from a friend's recommendation.

From a show's episode picker you can also take future episodes without downloading anything now — **Watch for releases**, which arms the show and adds it to your watchlist.

To stop, set the title's mode to **Off**. Its row stays on your watchlist, and the choice sticks — see above.

## Automatic downloads

When Prowlarr + a download client are configured and tested green, release tracking can download new episodes and movies for you. As tracked releases air, Media Centaur batches what's newly available into a **download plan** — the same plan you'd get from a manual search (see [Searching & Downloading](Searching-and-Downloading)) — so a whole season dropping at once is consolidated into a season pack instead of ten separate downloads.

What happens to that plan depends on the title's [tracking mode](Watchlist#tracking-modes). A title left on **Default** follows the global setting at **Settings → Acquisition → Auto-acquisition defaults**, and changes when you change it:

- **Auto-grab all releases** (default) — the plan is approved and grabbed automatically. Every grab shows up on the Incoming page with full provenance, so you can always see what was decided and why.
- **Ask first** — the plan parks as a ready draft on the Incoming page; you review and approve (or steer, or discard) it yourself. Parked drafts never expire.
- **Off (notify only)** — tracking is informational; nothing is planned or grabbed. Searching from the Incoming page still works.

A title set to **Watch**, **Ask** or **Grab** uses that instead, and is unaffected by later changes to the global setting.

Quality is governed by the same settings: a **minimum** and **maximum** quality, plus **4K patience** — how long to hold out for a 4K release before settling for 1080p. A title can also carry its own acceptance below the global minimum: pressing **Take lower quality for this show** on a plan board stores it here, and from then on this title's searches accept the best release that exists. **Undo** on the board clears it; once the board is gone, open the title from Coming up and press **Reset** on the acceptance row under *Automation*.

### The waiting state

An episode that has aired but isn't on your indexers yet stays wanted — release tracking re-checks indexers on a decaying schedule (frequently for the first couple of days, then less often, forever) and starts the download within minutes of a release appearing. Once a pursuit is underway the card's pill switches to **In pursuit** — click it to jump to the live download lower on the page. Giving up is your call, never a timeout.

### Manual control

- **The tracking control** sets a single title's mode without leaving the page (it says nothing will download while Prowlarr isn't configured, since there is nothing to grab).
- **Cancelling** a tracking-born download (in Incoming's In flight section) tells release tracking to stop wanting those episodes — they won't be re-grabbed on the next pass. (You can still get them later via a manual search.)
- **Dropping a title to Watch or Off** stops still-searching downloads for it on the next sweep; anything actively downloading is left for you to cancel in In flight.

If Prowlarr is not configured (or its connection test hasn't passed), tracking is informational only — no plans, no grabs, nothing lost: wants accumulate and the first healthy pass plans the backlog.

## What it doesn't do

- Release Tracking never notifies you by email, push, or SMS. Notifications are in-app only.
- It doesn't add new titles to your library for you. On its own it only follows up on titles you already own — own the first film of a series and Media Centaur starts tracking its announced sequel; own nothing from the series and nothing is tracked until you arm it yourself.
- It doesn't grab anything without Prowlarr configured. With no Prowlarr, Release Tracking is informational only.

## Related

- **[Watchlist](Watchlist)** — the list of titles you want, and where you set tracking modes.
- **[Searching & Downloading](Searching-and-Downloading)** — plans, pursuits, and the rest of the Incoming page.
- **[Prowlarr Integration](Prowlarr-Integration)** — required for automatic downloads.
- **[Settings Reference](Settings-Reference)** — refresh interval, auto-acquisition defaults.
