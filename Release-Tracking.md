# Release Tracking

Release Tracking is Media Centaur's "what's coming" feature. It periodically checks TMDB for upcoming movies and new TV seasons tied to the shows in your library, and surfaces them in the UI before you notice they've dropped.

[![Upcoming — calendar and tracking](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/upcoming-calendar.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/upcoming-calendar.png)

## What it tracks

- **Upcoming movies** linked to a movie series you already own (the next entry in a trilogy or franchise you follow).
- **New TV seasons** for any TV series in your library (next season of anything you follow).
- **Release dates** as TMDB knows them — which sometimes shift; tracking updates automatically.

## Where it appears

Tracked items live on their own page at **Upcoming** in the sidebar (or `/upcoming`). The page combines a month calendar, a tracking list, "active shows" cards with recent + next-up episodes folded together, and a recent-changes feed. Each row shows what's coming, when, and (if Prowlarr is configured) a live acquisition badge — watching, downloading, completed, and so on.

Older bookmarks pointing at `/?zone=upcoming` are redirected automatically.

## Tuning the schedule

Tracking is enabled by default. Adjust how often Media Centaur refreshes from TMDB at **Settings → Release Tracking → Refresh interval (hours)** (default 6). Smaller numbers mean fresher data and more TMDB calls; larger numbers mean less network traffic.

## Adding and removing tracked items

A new tracked item is created automatically when:

- A new movie is added to a movie series you already own.
- TMDB announces a new season of a TV series in your library.

To stop tracking an item, focus its row on the Upcoming page and press Enter (or A on the gamepad) to open the stop-tracking confirmation. The item is removed and won't be re-added unless TMDB drops it and re-adds it later.

## Automatic downloads

When Prowlarr + a download client are configured and tested green, release tracking can download new episodes and movies for you. As tracked releases air, Media Centaur batches what's newly available into a **download plan** — the same plan you'd get from a manual search (see [Searching & Downloading](Searching-and-Downloading)) — so a whole season dropping at once is consolidated into a season pack instead of ten separate downloads.

What happens to that plan depends on the **default mode** at **Settings → Acquisition → Auto-acquisition defaults**:

- **Auto-grab all releases** (default) — the plan is approved and grabbed automatically. Every grab shows up on the Download page with full provenance, so you can always see what was decided and why.
- **Ask first** — the plan parks as a ready draft on the Download page; you review and approve (or steer, or discard) it yourself. Parked drafts never expire.
- **Off (notify only)** — tracking is informational; nothing is planned or grabbed. Searching from the Download page still works.

Quality is governed by the same settings: a **minimum** and **maximum** quality, plus **4K patience** — how long to hold out for a 4K release before settling for 1080p.

### The waiting state

An episode that has aired but isn't on your indexers yet shows an eye icon — **Watching** — on its Upcoming tile. Nothing is downloading (so nothing appears on the Download page beyond a count); release tracking simply re-checks indexers on a decaying schedule — frequently for the first couple of days, then less often, forever — and grabs it within minutes of a release appearing. Giving up is your call, never a timeout.

### Manual control

- **Queue all (N)** on a show's Upcoming card builds a plan for every pending episode and parks it on the Download page for your approval — regardless of the item's mode.
- **Cancelling** a tracking-born download tells release tracking to stop wanting those episodes — they won't be re-grabbed on the next pass. (You can still get them later via a manual search or Queue all.)
- **Flipping the mode to Off** mid-flight discards any parked drafts and stops still-searching downloads for that item on the next sweep; anything actively downloading is left for you to cancel on the Download page.

If Prowlarr is not configured (or its connection test hasn't passed), tracking is informational only — no plans, no grabs, nothing lost: wants accumulate and the first healthy pass plans the backlog.

## What it doesn't do

- Release Tracking never notifies you by email, push, or SMS. Notifications are in-app only.
- It doesn't add new titles for you — only tracks follow-ups to titles already in your library. Own the first film of a series and Media Centaur starts tracking its announced sequel; own nothing from the series and nothing is tracked.
- It doesn't grab anything without Prowlarr configured. With no Prowlarr, Release Tracking is informational only.

## Related

- **[Searching & Downloading](Searching-and-Downloading)** — plans, pursuits, and the Download page.
- **[Prowlarr Integration](Prowlarr-Integration)** — required for automatic downloads.
- **[Settings Reference](Settings-Reference)** — refresh interval, auto-acquisition defaults.
