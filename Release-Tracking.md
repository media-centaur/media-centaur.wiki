# Release Tracking

Release Tracking is Media Centaur's "what's coming" feature. It periodically checks TMDB for upcoming movies and new TV seasons tied to the shows in your library, and surfaces them in the UI before you notice they've dropped.

## What it tracks

- **Upcoming movies** linked to a movie series you already own (the next entry in a trilogy or franchise you follow).
- **New TV seasons** for any TV series in your library (next season of anything you follow).
- **Release dates** as TMDB knows them — which sometimes shift; tracking updates automatically.

## Where it appears

Tracked items fill the **Coming up** tab on the [Incoming](Searching-and-Downloading) page (`/incoming`, in the sidebar's Watch group). One row per tracked title, nearest first, carrying its next release: a date that gets more explicit with distance (Tonight → Tue → Fri Jul 17 → Aug 6) and a status pill. A whole season dropping on one day collapses into one "all N episodes at once" row. Past the first six titles the list caps — **Show all N** grows it in place. Titles TMDB hasn't dated yet — a show on hiatus, a movie with no announced date — sit collapsed behind a **"Not scheduled yet · N"** line at the end of the list; click it to show them as rows, with the media type in place of a date. They open and manage exactly like dated rows.

The status pills:

| Pill | Meaning |
|---|---|
| **Landed** | You already have it |
| **In pursuit** | Released and being grabbed now — click the pill to jump to the live download lower on the page |
| **Will grab** | A future release that will be grabbed automatically the moment it appears — shown only when a grab will genuinely fire |
| **Tracked** | Dated, but won't auto-grab (auto-grab is off for it, or Prowlarr isn't configured) |
| **In theaters** | A movie's theatrical date, shown for anticipation; Media Centaur doesn't grab theatrical releases — it waits for the digital one |

Click any row to open the **title modal** — the next release up top, the title's automation toggle, its full release timeline, recent activity, and a Stop-tracking control. The modal has its own URL (`/incoming?title=…`), so refresh and back/forward keep it open or closed as you left it.

A movie with both a digital and a physical date grabs **once**. In the timeline the earliest date shows **Will grab**; the later one reads **Grabs if still missing** — it only comes into play if the earlier grab turned up nothing by the time it arrives.

Older bookmarks pointing at `/?zone=upcoming` redirect to `/incoming`. A bookmark to `/upcoming` no longer does as of v1.8.0 — point it at `/incoming`.

## Tuning the schedule

Tracking is enabled by default. Adjust how often Media Centaur refreshes from TMDB at **Settings → Acquisition → Release tracking → Refresh interval (hours)** (default 6). Smaller numbers mean fresher data and more TMDB calls; larger numbers mean less network traffic.

## Adding and removing tracked items

A new tracked item is created automatically when:

- A new movie is added to a movie series you already own.
- TMDB announces a new season of a TV series in your library.

To stop tracking an item, open its detail panel (click the entry, or focus it and press Enter / A on the gamepad) and choose **Stop tracking** — press it twice, the first press arms it. The item is removed and won't be re-added unless TMDB drops it and re-adds it later. To add a title you don't own yet — an upcoming movie, say — type it into the Incoming search box: a result that isn't out yet offers **Track release** directly. From a show's episode picker you can also track without downloading anything now — **Track only**, which hands future episodes to release tracking.

## Automatic downloads

When Prowlarr + a download client are configured and tested green, release tracking can download new episodes and movies for you. As tracked releases air, Media Centaur batches what's newly available into a **download plan** — the same plan you'd get from a manual search (see [Searching & Downloading](Searching-and-Downloading)) — so a whole season dropping at once is consolidated into a season pack instead of ten separate downloads.

What happens to that plan depends on the **default mode** at **Settings → Acquisition → Auto-acquisition defaults**:

- **Auto-grab all releases** (default) — the plan is approved and grabbed automatically. Every grab shows up on the Incoming page with full provenance, so you can always see what was decided and why.
- **Ask first** — the plan parks as a ready draft on the Incoming page; you review and approve (or steer, or discard) it yourself. Parked drafts never expire.
- **Off (notify only)** — tracking is informational; nothing is planned or grabbed. Searching from the Incoming page still works.

Quality is governed by the same settings: a **minimum** and **maximum** quality, plus **4K patience** — how long to hold out for a 4K release before settling for 1080p. A title can also carry its own acceptance below the global minimum: pressing **Take lower quality for this show** on a plan board stores it here, and from then on this title's searches accept the best release that exists. **Undo** on the board clears it; once the board is gone, open the title from Coming up and press **Reset** on the acceptance row under *Automation*.

### The waiting state

An episode that has aired but isn't on your indexers yet stays wanted — release tracking re-checks indexers on a decaying schedule (frequently for the first couple of days, then less often, forever) and starts the download within minutes of a release appearing. Once a pursuit is underway the card's pill switches to **In pursuit** — click it to jump to the live download lower on the page. Giving up is your call, never a timeout.

### Manual control

- **The detail panel's automation toggle** flips auto-grab on or off for a single title without leaving the page (it's hidden when Prowlarr isn't configured, since there's nothing to grab).
- **Cancelling** a tracking-born download (in Incoming's In flight section) tells release tracking to stop wanting those episodes — they won't be re-grabbed on the next pass. (You can still get them later via a manual search.)
- **Turning a title's auto-grab off** stops still-searching downloads for it on the next sweep; anything actively downloading is left for you to cancel in In flight.

If Prowlarr is not configured (or its connection test hasn't passed), tracking is informational only — no plans, no grabs, nothing lost: wants accumulate and the first healthy pass plans the backlog.

## What it doesn't do

- Release Tracking never notifies you by email, push, or SMS. Notifications are in-app only.
- It doesn't add new titles for you — only tracks follow-ups to titles already in your library. Own the first film of a series and Media Centaur starts tracking its announced sequel; own nothing from the series and nothing is tracked.
- It doesn't grab anything without Prowlarr configured. With no Prowlarr, Release Tracking is informational only.

## Related

- **[Searching & Downloading](Searching-and-Downloading)** — plans, pursuits, and the rest of the Incoming page.
- **[Prowlarr Integration](Prowlarr-Integration)** — required for automatic downloads.
- **[Settings Reference](Settings-Reference)** — refresh interval, auto-acquisition defaults.
