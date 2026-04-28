# Release Tracking

Release Tracking is Media Centarr's "what's coming" feature. It periodically checks TMDB for upcoming movies and new TV seasons tied to the shows in your library, and surfaces them in the UI before you notice they've dropped.

[![Upcoming — calendar and tracking](https://raw.githubusercontent.com/media-centarr/media-centarr/main/docs-site/assets/screenshots/upcoming-calendar.png)](https://cdn.jsdelivr.net/gh/media-centarr/media-centarr-assets@main/screenshots/upcoming-calendar.png)

## What it tracks

- **Upcoming movies** linked to a movie series you already own (next Dune, next Mission: Impossible, etc.).
- **New TV seasons** for any TV series in your library (next season of anything you follow).
- **Release dates** as TMDB knows them — which sometimes shift; tracking updates automatically.

## Where it appears

Tracked items live on their own page at **Upcoming** in the sidebar (or `/upcoming`). The page combines a month calendar, a tracking list, "active shows" cards with recent + next-up episodes folded together, and a recent-changes feed. Each row shows what's coming, when, and (if Prowlarr is configured) a Grab affordance when a release becomes available.

Older bookmarks pointing at `/?zone=upcoming` are redirected automatically.

## Tuning the schedule

Tracking is enabled by default. Adjust how often Media Centarr refreshes from TMDB at **Settings → Release Tracking → Refresh interval (hours)** (default 24). Smaller numbers mean fresher data and more TMDB calls; larger numbers mean less network traffic.

## Adding and removing tracked items

A new tracked item is created automatically when:

- A new movie is added to a movie series you already own.
- TMDB announces a new season of a TV series in your library.

To stop tracking an item, focus its row on the Upcoming page and press Enter (or A on the gamepad) to open the stop-tracking confirmation. The item is removed and won't be re-added unless TMDB drops it and re-adds it later.

## Grabbing a release

When a tracked release becomes available *and* Prowlarr + a download client are both configured and tested green, a **Grab** button appears on the row. Pressing Grab routes the request through Prowlarr to your download client. See [Prowlarr Integration](Prowlarr-Integration).

If Prowlarr is not configured (or its connection test hasn't passed), the row is informational only.

## What it doesn't do

- Release Tracking never notifies you by email, push, or SMS. Notifications are in-app only.
- It doesn't add new titles for you — only tracks follow-ups to titles already in your library. If you add *Dune* to your library, Media Centarr starts tracking *Dune: Part Two*. If you don't own *Dune*, nothing is tracked.
- It doesn't grab anything without Prowlarr configured. With no Prowlarr, Release Tracking is informational only.

## Related

- **[Prowlarr Integration](Prowlarr-Integration)** — required for grab buttons.
- **[Settings Reference](Settings-Reference)** — tuning the refresh interval.
