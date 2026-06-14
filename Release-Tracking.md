# Release Tracking

Release Tracking is Media Centaur's "what's coming" feature. It periodically checks TMDB for upcoming movies and new TV seasons tied to the shows in your library, and surfaces them in the UI before you notice they've dropped.

[![Upcoming — the release forecast](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/upcoming-calendar.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/upcoming-calendar.png)

## What it tracks

- **Upcoming movies** linked to a movie series you already own (the next entry in a trilogy or franchise you follow).
- **New TV seasons** for any TV series in your library (next season of anything you follow).
- **Release dates** as TMDB knows them — which sometimes shift; tracking updates automatically.

## Where it appears

Tracked items live on their own page at **Upcoming** in the sidebar (or `/upcoming`). It's a **time-first forecast**: a vertical timeline (the *rail*) of upcoming releases in date order, grouped by relative time — Today, This week, Next week, Later, Beyond. Prominence follows proximity: the nearest release gets a full hero card, the second-nearest a smaller feature banner, and everything further out a compact row. A quiet **mini-month** sits alongside it as a calendar overview (release days are dotted; click a day to jump the rail). Titles you track that have nothing scheduled yet — a show on hiatus, a movie with no announced date — collect in a quiet **"Tracking — nothing scheduled yet"** list at the bottom.

Each entry shows what drops (an episode, a whole-season drop, a movie's digital or theatrical date) and an honest status:

- **Auto-grabbing** (green) — Media Centaur will fetch this automatically when it releases.
- **Grabbing** (blue) — it's released and being acquired now (searching indexers or downloading); click through to the **Download** page to watch its progress.
- **In your library** (green) — it landed.
- **In theaters** (muted) — a movie's theatrical date, shown for anticipation; Media Centaur doesn't grab theatrical releases — it waits for the digital one. A movie with both dates appears twice, each clearly labelled.
- **Upcoming** (plain) — tracked, but it won't auto-grab (auto-grab is off for it, or Prowlarr isn't configured).

Click any entry to open its **detail panel** — the title's automation toggle, its full release timeline, recent activity, and a Stop-tracking control.

Older bookmarks pointing at `/?zone=upcoming` are redirected automatically.

## Tuning the schedule

Tracking is enabled by default. Adjust how often Media Centaur refreshes from TMDB at **Settings → Release Tracking → Refresh interval (hours)** (default 6). Smaller numbers mean fresher data and more TMDB calls; larger numbers mean less network traffic.

## Adding and removing tracked items

A new tracked item is created automatically when:

- A new movie is added to a movie series you already own.
- TMDB announces a new season of a TV series in your library.

To stop tracking an item, open its detail panel (click the entry, or focus it and press Enter / A on the gamepad) and choose **Stop tracking**. The item is removed and won't be re-added unless TMDB drops it and re-adds it later. To add a title you don't own yet — an upcoming movie, say — use **Track something** at the top of the page.

## Automatic downloads

When Prowlarr + a download client are configured and tested green, release tracking can download new episodes and movies for you. As tracked releases air, Media Centaur batches what's newly available into a **download plan** — the same plan you'd get from a manual search (see [Searching & Downloading](Searching-and-Downloading)) — so a whole season dropping at once is consolidated into a season pack instead of ten separate downloads.

What happens to that plan depends on the **default mode** at **Settings → Acquisition → Auto-acquisition defaults**:

- **Auto-grab all releases** (default) — the plan is approved and grabbed automatically. Every grab shows up on the Download page with full provenance, so you can always see what was decided and why.
- **Ask first** — the plan parks as a ready draft on the Download page; you review and approve (or steer, or discard) it yourself. Parked drafts never expire.
- **Off (notify only)** — tracking is informational; nothing is planned or grabbed. Searching from the Download page still works.

Quality is governed by the same settings: a **minimum** and **maximum** quality, plus **4K patience** — how long to hold out for a 4K release before settling for 1080p.

### The waiting state

An episode that has aired but isn't on your indexers yet keeps its **Auto-grabbing** status — release tracking re-checks indexers on a decaying schedule (frequently for the first couple of days, then less often, forever) and starts the download within minutes of a release appearing. Once a pursuit is underway the entry switches to **Grabbing** and links to the Download page. Giving up is your call, never a timeout.

### Manual control

- **The detail panel's automation toggle** flips auto-grab on or off for a single title without leaving the page (it's hidden when Prowlarr isn't configured, since there's nothing to grab).
- **Cancelling** a tracking-born download (on the Download page) tells release tracking to stop wanting those episodes — they won't be re-grabbed on the next pass. (You can still get them later via a manual search.)
- **Turning a title's auto-grab off** stops still-searching downloads for it on the next sweep; anything actively downloading is left for you to cancel on the Download page.

If Prowlarr is not configured (or its connection test hasn't passed), tracking is informational only — no plans, no grabs, nothing lost: wants accumulate and the first healthy pass plans the backlog.

## What it doesn't do

- Release Tracking never notifies you by email, push, or SMS. Notifications are in-app only.
- It doesn't add new titles for you — only tracks follow-ups to titles already in your library. Own the first film of a series and Media Centaur starts tracking its announced sequel; own nothing from the series and nothing is tracked.
- It doesn't grab anything without Prowlarr configured. With no Prowlarr, Release Tracking is informational only.

## Related

- **[Searching & Downloading](Searching-and-Downloading)** — plans, pursuits, and the Download page.
- **[Prowlarr Integration](Prowlarr-Integration)** — required for automatic downloads.
- **[Settings Reference](Settings-Reference)** — refresh interval, auto-acquisition defaults.
