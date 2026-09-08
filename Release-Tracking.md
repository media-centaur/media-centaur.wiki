# Release Tracking

Release Tracking is Media Centaur's "what's coming" feature. It periodically checks TMDB for upcoming movies and new TV seasons tied to the shows in your library, and surfaces them in the UI before you notice they've dropped.

## What gets tracked, and why it stops

A title is tracked because you set it to **Follow** or higher, and for no other reason. Adding a series to your library does not start following it; neither does downloading one. See [Tracking](Watchlist#tracking) for the settings and what each does.

That cuts both ways:

- **Deleting a series from your library does not stop tracking it.** Your setting is yours, and losing the files says nothing about whether you still want new episodes.
- **Setting a title to Off stops it, and deletes it.** The title leaves your list and Media Centaur stops keeping its release calendar. There is no "off but remembered" state, because nothing can turn tracking back on except you.

**Release dates** are as TMDB knows them — which sometimes shift; tracking updates automatically.

## Where it appears

Tracked titles with a dated release fill the **Coming up** tab on the [Incoming](Searching-and-Downloading) page (`/incoming`, in the sidebar's Watch group). One row per title, nearest first, carrying its next release: a date that gets more explicit with distance (Tonight → Tue → Fri Jul 17 → Aug 6) and a status pill. A whole season dropping on one day collapses into one "all N episodes at once" row. Past the first six titles the list caps — **Show all N** grows it in place.

Titles TMDB hasn't dated yet — a show on hiatus, a movie with no announced date — do not appear here. Coming up is the schedule, and they have nothing to schedule. They are on your [Watchlist](Watchlist), or in your [Library](Browsing-Your-Library), with their tracking level on the row.

A release that has already come out and is still missing stays on Coming up for as long as Media Centaur is searching for it — the date reads as how long ago it came out ("5 days ago", "May 1998") and the pill reads **Searching**. That includes old gaps in a series you own: a followed series in Default or Grab wants every episode it is missing. If you do not want those searched for, open the row and set the title's tracking to Follow or Off; the row leaves the shelf when the searching stops. A release that landed stays for a week as a **Landed** row, then it is the History tab's.

The status pills:

| Pill | Meaning |
|---|---|
| **Landed** | You already have it |
| **In pursuit** | Released and being grabbed now — click the pill to jump to the live download lower on the page |
| **Will grab** | A future release that will be grabbed automatically the moment it appears — shown only when a grab will genuinely fire |
| **Searching** | A release whose date has passed that you still don't have — indexers are being re-checked for it now |
| **Tracked** | Dated, but won't auto-grab (auto-grab is off for it, or Prowlarr isn't configured) |
| **In theaters** | A movie's theatrical date, shown for anticipation; Media Centaur doesn't grab theatrical releases — it waits for the digital one |

Click any row to open the title — the next release up top, its full release timeline, the tracking control, and recent activity. It has its own URL (`/incoming?title=…`), so refresh and back/forward keep it open or closed as you left it. Titles your library already has open in the [Library](Browsing-Your-Library) instead, and carry the same timeline and control there.

A movie with both a digital and a physical date grabs **once**. In the timeline the earliest date shows **Will grab**; the later one reads **Grabs if still missing** — it only comes into play if the earlier grab turned up nothing by the time it arrives.

Older bookmarks pointing at `/?zone=upcoming` redirect to `/incoming`. A bookmark to `/upcoming` no longer does as of v1.8.0 — point it at `/incoming`.

## Tuning the schedule

Tracking is enabled by default. Adjust how often Media Centaur refreshes from TMDB at **Settings → Acquisition → Release tracking → Refresh interval (hours)** (default 6). Smaller numbers mean fresher data and more TMDB calls; larger numbers mean less network traffic.

## Starting and stopping

Nothing starts tracking on its own. Adding a series to your library, downloading one, or accepting a lower quality on a plan board all leave the title where you put it.

To track anything — a show you own, an upcoming movie, something a friend recommended — open it and set its tracking to **Follow** or higher. That is the same act as putting it on your [Watchlist](Watchlist): your list and the titles Media Centaur watches for are one record, at different strengths. Reach a title from the Incoming search box, from the Discovery page, or from a friend's recommendation.

From a show's episode picker you can also take future episodes without downloading anything now — **Watch for releases**, which sets the show to Follow and puts it on your list.

To stop, set the title to **Off**. That takes it off your list and deletes its release calendar; there is no "off but remembered" state, because nothing except you can start it again.

## Automatic downloads

When Prowlarr + a download client are configured and tested green, release tracking can download new episodes and movies for you. As tracked releases air, Media Centaur batches what's newly available into a **download plan** — the same plan you'd get from a manual search (see [Searching & Downloading](Searching-and-Downloading)) — so a whole season dropping at once is consolidated into a season pack instead of ten separate downloads.

What happens to that plan depends on the title's [tracking setting](Watchlist#tracking). A title left on **Default** follows the global setting at **Settings → Acquisition → Auto-acquisition defaults**, and changes when you change it:

- **Auto-grab all releases** (default) — the plan is approved and grabbed automatically. Every grab shows up on the Incoming page with full provenance, so you can always see what was decided and why.
- **Ask first** — the plan parks as a ready draft on the Incoming page; you review and approve (or steer, or discard) it yourself. Parked drafts never expire.
- **Off (notify only)** — tracking is informational; nothing is planned or grabbed. Searching from the Incoming page still works.

A title set to **Follow**, **Ask** or **Grab** uses that instead, and is unaffected by later changes to the global setting.

Quality is governed by the same settings: a **minimum** and **maximum** quality, plus **4K patience** — how long to hold out for a 4K release before settling for 1080p. A title can also carry its own acceptance below the global minimum: pressing **Take lower quality for this show** on a plan board stores it here, and from then on this title's searches accept the best release that exists. **Undo** on the board clears it; once the board is gone, open the title from Coming up and press **Reset** on the acceptance row under *Automation*.

### The waiting state

An episode that has aired but isn't on your indexers yet stays wanted — release tracking re-checks indexers on a decaying schedule (frequently for the first couple of days, then less often, forever) and starts the download within minutes of a release appearing. Once a pursuit is underway the card's pill switches to **In pursuit** — click it to jump to the live download lower on the page. Giving up is your call, never a timeout.

### Manual control

- **The tracking control** sets a single title's mode without leaving the page (it says nothing will download while Prowlarr isn't configured, since there is nothing to grab).
- **Cancelling** a tracking-born download (in Incoming's In flight section) tells release tracking to stop wanting those episodes — they won't be re-grabbed on the next pass. (You can still get them later via a manual search.)
- **Dropping a title to Follow or Off** stops still-searching downloads for it on the next sweep; anything actively downloading is left for you to cancel in In flight.

If Prowlarr is not configured (or its connection test hasn't passed), tracking is informational only — no plans, no grabs, nothing lost: wants accumulate and the first healthy pass plans the backlog.

## What it doesn't do

- Release Tracking never notifies you by email, push, or SMS. Notifications are in-app only.
- It doesn't add new titles to your library for you, and it doesn't pick titles to track. It follows up only on the titles you set to **Follow** or higher yourself — including the announced sequel to a film series, once you have set that series to follow.
- It doesn't grab anything without Prowlarr configured. With no Prowlarr, Release Tracking is informational only.

## Related

- **[Watchlist](Watchlist)** — the list of titles you want, and where you set tracking.
- **[Searching & Downloading](Searching-and-Downloading)** — plans, pursuits, and the rest of the Incoming page.
- **[Prowlarr Integration](Prowlarr-Integration)** — required for automatic downloads.
- **[Settings Reference](Settings-Reference)** — refresh interval, auto-acquisition defaults.
