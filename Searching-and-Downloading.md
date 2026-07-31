# Searching & Downloading

Searching and downloading happens on the **Incoming** page (`/incoming`, in the sidebar's Watch group), which also carries the release-tracking shelf. The page is always visible; the download features described here — release search, plans, grabs — appear once [Prowlarr](Prowlarr-Integration) and a download client pass their connection tests. Until then, Incoming shows only its tracking side (see [Release Tracking](Release-Tracking)). Old `/download` links and bookmarks redirect to `/incoming`.

Top to bottom, the page:

| Zone | What's there |
|---|---|
| Search | Media mode (search TMDB for a title) or release mode (search your indexers directly) |
| Coming up | Tracked releases as a shelf — see [Release Tracking](Release-Tracking) |
| Draft plans | Proposed plans awaiting your approval; durable across reloads |
| In flight | Live downloads, with progress |
| Recently landed | The newest outcomes; **View all** expands it in place into the full archive, with Failed / Cancelled / Succeeded filters and a title search |
| Other downloads | Client torrents that match no tracked pursuit |
| Storage | Free space on the drives downloads land on |

The acquisition side revolves around three ideas: the **search box**, **download plans**, and **pursuits**.

## Free space at a glance

Storage sits at the bottom of the page: how much room is left on the drives your downloads land on — e.g. *"288 GiB free on /mnt/videos"* — so you can tell before you grab whether it'll fit. While space is healthy it stays a single quiet line. If a drive runs low, or you keep media directories on more than one disk, it opens into a per-drive breakdown with a usage bar for each. Only drives that actually hold a media directory are shown, since that's where downloads go.

## The search box

The hero search at the top of the page has two modes:

- **Media mode** (default) asks *"What do you want to watch?"* Typing searches TMDB; results open in a panel over the page. The best match is previewed in a spotlight — poster, year, a short description, and a **Tracked** tag where release tracking already follows the title — and pointing at (or navigating to) any other result previews it the same way, so you can confirm a match before committing. Picking a title (the row, or the spotlight's button) starts a **download plan** for it. Click anywhere else to close the panel. With the field empty, clicking into it shows shows from your library you aren't tracking yet as one-click **Track** cards — the **Track something** card on the shelf drops you here too.
- **Release mode** is the raw release-name search for when you know exactly what you're looking for. The box flips to a query field — type and press Enter to search your indexers directly; matching releases list below, pick one to grab it. Supports brace expansion — `Show S0{1,2}` runs both searches at once.

The toggle between modes lives inside the search card.

## Download plans

A plan is Media Centaur's proposal for how to get a title: which episodes (or which movie), and which release for each. For a TV season that means the planner weighs individual episodes against season packs. A pack only wins when you want **most of what it contains** — the **Pack threshold** setting (default 75%, see [Settings Reference](Settings-Reference#prowlarr--download-clients)). Want a whole season and an acceptable season pack covers it in one grab; want one episode of a 24-episode season and you get just that episode, never the whole season. Within a span the pack does win, consolidation holds: an acceptable pack is never split into single-episode grabs just to upgrade one episode's quality — higher-quality alternatives stay one click away in the swap picker.

When the only release covering a wanted episode is an over-broad pack — no single-episode release exists — the episode is left as a gap and the pack is surfaced as an explicit **offer** ("only a Season 1 pack covers it … Grab the pack"), so the over-grab is your choice, not an automatic one.

When releases exist but none matches your quality preference, the board says so instead of leaving a bare gap — *"Nothing matching your quality preference"* — and **Show them** lists the lower-quality candidates with their real resolution. Grabbing one takes it for that title only; your quality preference is unchanged.

The search itself runs **broadest-first**: one search for an all-in-one release, then season packs, then individual episodes — and each deeper step only runs for episodes the broader steps left uncovered (or left as a too-small slice of a pack). A ten-season show whose season packs are all available costs a couple of dozen indexer searches, not hundreds. While the plan is being worked out, an expectation panel on the board narrates exactly this: what will happen, which step is running, what each finished step changed, and which steps were skipped because everything was already covered.

When you pick a title in media mode, the plan opens in a modal:

- Every wanted unit is listed with the release the planner assigned it — or marked unfound if nothing acceptable exists yet.
- You can steer before committing: swap a unit to a different release, or exclude a release everywhere and let the planner re-solve.
- **Options** opens the swap picker with every alternative the searches have already seen. Because the search stops as soon as everything is covered, the picker can start sparse or empty — **Find more** runs that span's own searches on demand and fills it (already-fresh searches are reused, so it's cheap).
- **✕** on a release row removes it: the release is excluded from the whole plan and the planner re-solves without it. Don't want the all-in-one pack at all? Remove it and the next search drills down to season packs instead.
- **Overlap warnings.** Swapping one episode to its own release while a pack still covers that span means the pack would download those episodes anyway — duplicate data. The board flags this ("they'd download twice") with a one-click fix that removes the containing pack and re-solves, keeping your narrower choice.
- **Track only** (on a show's episode picker) and **Track release** (on a movie's confirmation) follow the title's future releases through release tracking without downloading anything now.
- **Approve & grab** sends every assigned release to your download client as one tracked download (a *pursuit*).
- **Discard** drops the proposal — nothing was grabbed.

Two handoffs connect plans to [Release Tracking](Release-Tracking):

- **Track these later** — when some episodes can't be found yet, one click hands the missing ones to release tracking, which keeps watching indexers and grabs them when they appear.
- **Grab future episodes** — a toggle on the plan; when the download completes, the show is added to release tracking so future episodes arrive automatically.

Plans created by release tracking itself (in **Ask first** mode — see [Release Tracking](Release-Tracking#automatic-downloads)) appear on this page as ready drafts awaiting your approval, with the same modal to steer them. A draft row opens with a click anywhere on it.

## Pursuits

Every approved plan and every release-mode grab becomes a **pursuit** — a tracked download with live queue status, a timeline, and intervention controls (swap release, cancel). Cancelling a pursuit also stops its in-flight downloads in your download client (partial data is deleted; anything already imported into your library stays). The same cleanup applies when a release is *replaced*: swap to an alternative release — or let Media Centaur abandon a dead one (no seeders) and search again — and the old download is removed from your client rather than lingering there ownerless. The lifecycle from grab to library is described in [Prowlarr Integration → How a grab completes](Prowlarr-Integration#how-a-grab-completes).

A multi-episode plan is **one** pursuit with a board showing each episode's progress — a season pack downloads as a single unit covering all of them. As files arrive, each one checks off exactly its own episode; the pursuit completes only when everything you asked for has landed.

## Related

- **[Prowlarr Integration](Prowlarr-Integration)** — required setup, grab lifecycle.
- **[Release Tracking](Release-Tracking)** — automatic downloads for tracked shows.
- **[Download Clients](Download-Clients)** — queue view drivers.
