# Release Tracking

Release Tracking is Media Centarr's "what's coming" feature. It monitors TMDB daily for upcoming movies and new TV seasons tied to the shows in your library, and surfaces them in the UI before you notice they've dropped.

![Release tracking](https://raw.githubusercontent.com/media-centarr/media-centarr/main/docs-site/assets/screenshots/release-tracking.png)

## What it tracks

- **Upcoming movies** linked to a movie series you already own (next Dune, next Mission: Impossible, etc.).
- **New TV seasons** for any TV series in your library (next season of anything you follow).
- **Release dates** as TMDB knows them — which sometimes shift; tracking updates automatically.

## Enabling it

Release Tracking is on by default. If you've turned it off, flip it back on in **Settings → Release Tracking**. The schedule (daily check) and preferences (which regions to consider a "released" date) live there too.

## The Releases page

**Releases** in the top nav shows a calendar-style list:

- **Available now** — items TMDB has marked released. If Prowlarr is configured, each card shows a grab button (see [Prowlarr Integration](Prowlarr-Integration)). If not, the card is informational.
- **Upcoming** — items with a future release date. Sorted by date.
- **Status unclear** — items TMDB is inconsistent about (no global release date set, or regional variance). You can manually confirm or dismiss these.

## Automated acquisition

If Prowlarr is configured, Release Tracking can search for and grab new releases automatically as they become available:

- **4K preferred, 1080p accepted** — releases below 1080p are never grabbed automatically.
- **Retry on miss** — if nothing is available, it re-checks every 4 hours.
- **Per-item opt-out** — individual tracked items can be muted if you don't want them auto-acquired.

Manual grabs from the Search page always show all qualities so you can choose.

## What it doesn't do

- Release Tracking never notifies you by email, push, or SMS. Notifications are in-app only.
- It doesn't add new titles for you — only tracks follow-ups to titles already in your library. If you add *Dune* to your library, Media Centarr starts tracking *Dune: Part Two*. If you don't own *Dune*, nothing is tracked.
- It doesn't grab anything without Prowlarr configured. With no Prowlarr, Release Tracking is informational only.

## Related

- **[Prowlarr Integration](Prowlarr-Integration)** — required for automated grabs.
- **[Settings Reference](Settings-Reference)** — tuning the schedule and region preferences.
