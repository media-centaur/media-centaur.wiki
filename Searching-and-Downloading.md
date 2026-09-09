# Searching & Downloading

Searching and downloading happens on the **Incoming** page (`/incoming`, in the sidebar's Watch group), which also carries release tracking's Coming up tab. The page is always visible; the download features described here — release search, plans, grabs — appear once [Prowlarr](Prowlarr-Integration) and a download client pass their connection tests. Until then, Incoming shows only its tracking side (see [Release Tracking](Release-Tracking)). Old `/download` links and bookmarks redirect to `/incoming`.

The page opens with the search box; below it, three tabs hold everything else:

| Tab | What's there |
|---|---|
| Coming up | Tracked releases as a date-ordered agenda — see [Release Tracking](Release-Tracking) |
| Activity | What's moving now: draft plans awaiting your approval (durable across reloads), live downloads with progress, and client torrents that match no tracked pursuit |
| History | The archive of finished downloads, grouped under date headers (Today, Yesterday, This week, then by month) with Failed / Cancelled / Succeeded filters and a title search. It opens on the past week — or widens to the past month or quarter on its own when recent activity is sparse, so the first view is never near-empty — and **Show older** at the bottom walks further back. Filters and search always cover the whole archive, not just what's loaded |

The page opens on the tab that matters — Activity while something is in flight, Coming up otherwise. A small warning glyph appears beside the tabs when something needs you: a drive running low on space, Prowlarr unreachable, or indexers sitting out after failed searches. Hover it for the details — per-drive usage bars, which indexer and when it retries. While everything is healthy the glyph is absent.

The acquisition side revolves around three ideas: the **search box**, **download plans**, and **pursuits**.

## The search box

The search box at the top of the page has two modes:

- **Media mode** (default) asks *"What do you want to watch?"* Typing searches TMDB and the results list right in the page — no floating panel; clearing the query is the only dismissal. A row shows the title and what you already know about it: **In library** for one your library has, **On your list** for one on your [Watchlist](Watchlist), **Tracking: Follow** / **Ask** / **Grab** for one [tracking](Watchlist#tracking) is watching for. Clicking a row opens the title, and every act on it lives there — **Download** for a released title (which opens a **download plan** to steer first), the tracking ladder for one that isn't out yet, and **Recommend** to send it to your friends. Chips above the results narrow them to upcoming or released titles.
- **Release mode** is the raw release-name search for when you know exactly what you're looking for. The box flips to a query field — type and press Enter to search your indexers directly; matching releases list below, pick one to grab it. Supports brace expansion — `Show S0{1,2}` runs both searches at once.

The mode switch is the hint line under the box — the inactive mode's name is the link. Whenever the box has text in it, an ✕ at its right edge clears the search — box, results, and all — and refocuses the input for the next one.

## Download plans

A plan is Media Centaur's proposal for how to get a title: which episodes (or which movie), and which release for each. For a TV season that means the planner weighs individual episodes against season packs. A pack only wins when you want **most of what it contains** — the **Pack threshold** setting (default 75%, see [Settings Reference](Settings-Reference#prowlarr--download-clients)). Want a whole season and an acceptable season pack covers it in one grab; want one episode of a 24-episode season and you get just that episode, never the whole season. Within a span the pack does win, consolidation holds: an acceptable pack is never split into single-episode grabs just to upgrade one episode's quality — higher-quality alternatives stay one click away in the swap picker.

When the only release covering a wanted episode is an over-broad pack — no single-episode release exists — the episode is left as a gap and the pack is surfaced as an explicit **offer** ("only a Season 1 pack covers it … Grab the pack"), so the over-grab is your choice, not an automatic one.

When releases exist but none matches your quality preference, the board says so instead of leaving bare gaps. The verdict at the top of the board states it plainly — *"1 episode was found at your quality preference — the other 21 are available only in lower quality."* — and one row totals the affected episodes with the decision attached: **Take lower quality for this show** grabs the best release that exists for each of them and stores the acceptance on the title, so later seasons and re-searches of the same show don't ask again. Your quality preference for everything else is unchanged, and the board shows an accepted line with **Undo**. Accepting on a show you weren't tracking starts tracking it (the acceptance has to live somewhere durable — that place is the tracked title). On the episode grid these episodes render as blue-outlined cells rather than amber gaps — move the cursor onto any cell, or hover it, and the line under the grid names that episode and its best release; when a single episode (or a movie) is affected, **Show them** lists the lower-quality candidates with their real resolution and grabbing one takes it for that title without storing anything.

When something can't be found at all, the gap banner states what the search actually established, not a generic "not available":

- *"N results came back, but none looked like this movie"* — releases exist under similar names but none passed the title match. The line beneath shows the exact queries that ran and when. **Show them anyway** lists every rejected release with the reason it was rejected (didn't match this title / flagged suspicious / you excluded this earlier) — if the matcher got one wrong, choosing it assigns it to the plan. That's the recourse when you're sure a release *is* the right title.
- *"No indexer had anything for this title"* — the searches ran and genuinely returned nothing. Searching by hand with the same queries won't find more; a different query might.
- *"Nothing in the last known results (from N hours ago)"* — the emptiness is cached knowledge, not a fresh check. **Search again** asks your indexers live.

TV plans show the same diagnosis summed across the missing episodes (with the episode list in the evidence line); the rejected-release list is currently movie-only.

The search itself runs **broadest-first**: one search for an all-in-one release, then season packs, then individual episodes — and each deeper step only runs for episodes the broader steps left uncovered (or left as a too-small slice of a pack). A ten-season show whose season packs are all available costs a couple of dozen indexer searches, not hundreds. While the plan is being worked out, an expectation panel on the board narrates exactly this: what will happen, which step is running, what each finished step changed, and which steps were skipped because everything was already covered. Once the plan is ready that narration folds into a collapsed **How we searched** line at the bottom of the board — the verdict and the grid carry the story; the step-by-step is there when you want the receipts. A search in progress can be stopped with one press of **Stop searching** (nothing has been grabbed, so there is nothing to confirm); it takes effect within one search, not at the end of the ladder.

When you pick a title in media mode, the plan opens in a modal:

- Every wanted unit is listed with the release the planner assigned it — or marked unfound if nothing acceptable exists yet.
- You can steer before committing: swap a unit to a different release, or exclude a release everywhere and let the planner re-solve.
- **Options** opens the swap picker: the release you currently have leads the list marked **Current**, alternatives the searches have already seen follow — pick one to swap and re-solve immediately. Because the search stops as soon as everything is covered, the picker can start sparse or empty — **Find more** runs that span's own searches on demand and fills it (already-fresh searches are reused, so it's cheap).
- **✕** on a release row removes it: the release is excluded from the whole plan and the planner re-solves without it. Don't want the all-in-one pack at all? Remove it and the next search drills down to season packs instead.
- **Overlap warnings.** Swapping one episode to its own release while a pack still covers that span means the pack would download those episodes anyway — duplicate data. The board flags this ("they'd download twice") with a one-click fix that removes the containing pack and re-solves, keeping your narrower choice.
- **Watch for releases** (on a show's episode picker) follows the show's future episodes through [release tracking](Release-Tracking) without downloading anything now, and adds it to your [Watchlist](Watchlist). A movie's confirmation carries the same offer, but only while the movie isn't out yet — once it's released there's no future release to wait for.
- **Approve plan** sends every assigned release to your download client as one tracked download (a *pursuit*). The footer beside it shows what you're approving: coverage, release count, total size. Approving closes the plan and puts you back on **Activity**, where the download appears as an in-flight row — it proceeds on its own, and the row is there to click into when you want the detail.
- **Discard** (on a ready plan) drops the proposal — nothing was grabbed. It asks twice: the first press arms the button and relabels it *Click again to discard*, and anything else you touch cancels that. While the search is still running the footer offers **Stop searching** instead: one press, no confirmation.

Two handoffs connect plans to [Release Tracking](Release-Tracking):

- **Track these later** — when some episodes can't be found yet, one click hands the missing ones to release tracking, which keeps watching indexers and grabs them when they appear.
- **Grab future episodes** — a toggle on the plan; when the download completes, the show is added to release tracking so future episodes arrive automatically.

Plans created by release tracking itself (in **Ask first** mode — see [Release Tracking](Release-Tracking#automatic-downloads)) appear on this page as ready drafts awaiting your approval, with the same modal to steer them. A draft row opens with a click anywhere on it.

Drafts also arrive from one-click downloads on the [Watchlist](Watchlist#what-happens-after-download) and [Recommendations](Social#recommendations) and [Friends](Social#friends) tabs: those commit themselves when the search finds everything at your quality preference, and park here as a draft when anything needs your decision. Whenever a draft is waiting, the **Incoming** entry in the sidebar shows the count — the same pill the Review and Status entries use for things waiting on you. It stays until you approve or discard the draft.

## Pursuits

Every approved plan and every release-mode grab becomes a **pursuit** — a tracked download with live queue status, a timeline, and intervention controls (swap release, cancel). Cancel asks twice — the first press arms the button and relabels it *Click again to cancel*, and anything else you touch cancels that. Cancelling a pursuit also stops its in-flight downloads in your download client (partial data is deleted; anything already imported into your library stays). The same cleanup applies when a release is *replaced*: swap to an alternative release — or let Media Centaur abandon a dead one (no seeders) and search again — and the old download is removed from your client rather than lingering there ownerless. The lifecycle from grab to library is described in [Prowlarr Integration → How a grab completes](Prowlarr-Integration#how-a-grab-completes).

Each live download on the Activity tab carries its own ✕, and so does every row under **Other downloads** — the ones in your client that match no pursuit. Both ask twice the same way. They remove that single download and its partial data from your download client; they don't end the pursuit it belongs to — use the pursuit's own **Cancel** for that.

A multi-episode plan is **one** pursuit with a board showing each episode's progress — a season pack downloads as a single unit covering all of them. As files arrive, each one checks off exactly its own episode; the pursuit completes only when everything you asked for has landed.

## Related

- **[Prowlarr Integration](Prowlarr-Integration)** — required setup, grab lifecycle.
- **[Release Tracking](Release-Tracking)** — automatic downloads for tracked shows.
- **[Download Clients](Download-Clients)** — queue view drivers.
