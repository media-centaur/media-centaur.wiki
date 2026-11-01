# Searching & Downloading

Searching and downloading happens on the **Incoming** page (`/incoming`, in the sidebar's Watch group), which opens on your [Watchlist](Watchlist). The page is always visible; the download features described here — release search, plans, grabs — appear once [Prowlarr](Prowlarr-Integration) and a download client pass their connection tests. Until then, Incoming shows the search box and the watchlist only (see [Release Tracking](Release-Tracking)). Old `/download` links and bookmarks redirect to `/incoming`.

The page opens with the search box; below it, three tabs hold everything else:

| Tab | What's there |
|---|---|
| Watchlist | Every title you listed, one row each; a tracked one carries its next release and a status pill — see [Watchlist](Watchlist) and [Release Tracking](Release-Tracking) |
| Activity | What's moving now: draft plans awaiting your approval (durable across reloads), live downloads with where each one is, and jobs in your clients that match no tracked pursuit |
| History | The archive of finished downloads, grouped under date headers (Today, Yesterday, This week, then by month) with Failed / Cancelled / Succeeded filters and a title search. It opens on the past week — or widens to the past month or quarter on its own when recent activity is sparse, so the first view is never near-empty — and **Show older** at the bottom walks further back. Filters and search always cover the whole archive, not just what's loaded |

The page opens on the tab that matters — Activity while something is in flight, the Watchlist otherwise. Starting a download from anywhere switches Incoming to Activity, where the download appears: right away if you are on the page, and the next time you open it from the sidebar otherwise, until you pick another tab there. A small warning glyph appears beside the tabs when something needs you: a drive running low on space, Prowlarr unreachable, or indexers sitting out after failed searches. Hover it for the details — per-drive usage bars, which indexer and when it retries. While everything is healthy the glyph is absent.

The acquisition side revolves around three ideas: the **search box**, **download plans**, and **pursuits**.

## The search box

The search box at the top of the page has two modes:

- **Media mode** (default) asks *"What do you want to watch?"* Typing searches TMDB and the results list right in the page — no floating panel; clearing the query is the only dismissal. A row shows the title and what you already know about it: **In library** for one your library has, **On your list** for one on your [Watchlist](Watchlist), **Tracking: Follow** / **Ask** / **Grab** for one [tracking](Watchlist#tracking) is watching for. Clicking a row opens the title, and every act on it lives there — **Play** for one your library has, **Download** for a released title you don't (a movie or a season plans at once; **Choose episodes** on a series opens the episode picker first), the bookmark that adds it to your [Watchlist](Watchlist) (and, once it is on your list, the tracking controls) for one that isn't out yet, and **Review** to tell your friends what you think of it. Chips above the results narrow them to upcoming or released titles.
- **Release mode** is the raw release-name search for when you know exactly what you're looking for. The box flips to a query field — type and press Enter to search your indexers directly; matching releases list below, pick one to grab it. Supports brace expansion — `Show S0{1,2}` runs both searches at once.

The mode switch is the hint line under the box — the inactive mode's name is the link. Whenever the box has text in it, an ✕ at its right edge clears the search — box, results, and all — and refocuses the input for the next one.

The same media search sits at the top of the **Discovery** page while that feature is on (Settings → Feature Flags): the box over the page's hero, no hint line, and a query takes over the page until you clear it. It is the same search with the same results; Discovery is where it will live once the feature is finished.

## Download plans

A plan is Media Centaur's proposal for how to get a title: which episodes (or which movie), and which release for each. For a TV season that means the planner weighs individual episodes against season packs. A pack only wins when you want **most of what it contains** — the **Pack threshold** setting (default 75%, see [Settings Reference](Settings-Reference#prowlarr--download-clients)). Want a whole season and an acceptable season pack covers it in one grab; want one episode of a 24-episode season and you get just that episode, never the whole season. Within a span the pack does win, consolidation holds: an acceptable pack is never split into single-episode grabs just to upgrade one episode's quality — higher-quality alternatives stay one click away in the swap picker.

When the only release covering a wanted episode is an over-broad pack — no single-episode release exists — the episode is left as a gap and the pack is surfaced as an explicit **offer** ("only a Season 1 pack covers it … Grab the pack"), so the over-grab is your choice, not an automatic one.

When releases exist but none matches your quality preference, the board says so instead of leaving bare gaps. The verdict at the top of the board states it plainly — *"1 episode was found at your quality preference — the other 21 are available only in lower quality."* — and one row totals the affected episodes with the decision attached: **Take lower quality for this show** grabs the best release that exists for each of them and stores the acceptance on the title, so later seasons and re-searches of the same show don't ask again. Your quality preference for everything else is unchanged, and the board shows an accepted line with **Undo**. Accepting on a show you weren't tracking starts tracking it (the acceptance has to live somewhere durable — that place is the tracked title). On the episode grid these episodes render as blue-outlined cells rather than amber gaps — move the cursor onto any cell, or hover it, and the line under the grid names that episode and its best release; when a single episode (or a movie) is affected, **Show them** lists the lower-quality candidates with their real resolution and grabbing one takes it for that title without storing anything.

When something can't be found at all, the gap banner states what the search actually established, not a generic "not available":

- *"Not out yet — in theaters from Oct 3"* / *"In theaters since Aug 21 — digital release Oct 14"* — TMDB's release calendar says no home release exists yet, so no search could have found one. The dates are TMDB's US theatrical, digital and disc releases; when it lists no home date the line says so. The search receipts still show beneath. Movies only.
- *"N results came back, but none looked like this movie"* — releases exist under similar names but none passed the title match. The line beneath shows the exact queries that ran and when. **Show them anyway** lists every rejected release with the reason it was rejected (didn't match this title / flagged suspicious / you excluded this earlier) — if the matcher got one wrong, choosing it assigns it to the plan. That's the recourse when you're sure a release *is* the right title.
- *"No indexer had anything for this title"* — the searches ran and genuinely returned nothing. Searching by hand with the same queries won't find more; a different query might.
- *"Nothing in the last known results (from N hours ago)"* — the emptiness is cached knowledge, not a fresh check. **Search again** asks your indexers live.

TV plans show the same diagnosis summed across the missing episodes (with the episode list in the evidence line); the rejected-release list is currently movie-only.

The search itself starts at the **scope that fits what you asked for** — measured against the **Season packs** slider under Settings → Acquisition, which says how much of a pack you must want before it is taken automatically:

| You want | First search | Then, only for what is still missing |
|---|---|---|
| One episode, or a few scattered ones | each episode on its own | its season pack, then a complete-series pack — as offers to grab, never automatically |
| Most or all of a season | the season pack | the remaining episodes one by one; a complete-series pack as an offer |
| Several seasons or the whole show | one all-in-one release | season packs, then episodes, for whatever it left uncovered |

Each step only runs for episodes the steps before it left uncovered, and the search stops as soon as nothing is missing: one wanted episode whose single exists costs one indexer search. A ten-season show whose season packs are all available costs a couple of dozen, not hundreds. While the plan is being worked out, an expectation panel on the board narrates exactly this: what will happen, which step is running, what each finished step changed, and which steps were skipped because everything was already covered. Once the plan is ready that narration folds into a collapsed **How we searched** line at the bottom of the board — the verdict and the grid carry the story; the step-by-step is there when you want the receipts. A search in progress can be stopped with one press of **Stop searching** (nothing has been grabbed, so there is nothing to confirm); it takes effect within one search, not at the end of the run.

When you pick a title in media mode, the plan opens in a modal:

- Every wanted unit is listed with the release the planner assigned it — or marked unfound if nothing acceptable exists yet.
- You can steer before committing: swap a unit to a different release, or exclude a release everywhere and let the planner re-solve.
- **Options** opens the swap picker: the release you currently have leads the list marked **Current**, alternatives the searches have already seen follow — pick one to swap and re-solve immediately. Because the search stops as soon as everything is covered, the picker can start sparse or empty — **Find more** runs that span's own searches on demand and fills it (already-fresh searches are reused, so it's cheap).
- **Click an episode cell** to drop that episode from the plan; click it again to put it back. A dropped episode is struck through on the grid, stops counting toward what the plan wants, and the planner re-solves without it — the way to say "get the rest of the season, not this one" after the board has been built.
- **✕** on a release row removes it: the release is excluded from the whole plan and the planner re-solves without it. Don't want the all-in-one pack at all? Remove it and the next search drills down to season packs instead.
- **Overlap warnings.** Swapping one episode to its own release while a pack still covers that span means the pack would download those episodes anyway — duplicate data. The board flags this ("they'd download twice") with a one-click fix that removes the containing pack and re-solves, keeping your narrower choice.
- **Approve plan** sends every assigned release to your download client as one tracked download (a *pursuit*). The footer beside it shows what you're approving: coverage, release count, total size. Approving closes the plan and puts you back on **Activity**, where the download appears as an in-flight row — it proceeds on its own, and the row is there to click into when you want the detail.
- **Add to watchlist** appears in the footer when the plan found nothing at all — the place Approve would be. One press puts the title on your [Watchlist](Watchlist); the footer then reads *On your watchlist*, and the tracking switches (**Track release dates**, so its next release shows on the row) are in the title's view. A plan that found some of what you wanted keeps Approve and offers no shortcut.
- **Discard** (on a ready plan) drops the proposal — nothing was grabbed. It asks twice: the first press arms the button and relabels it *Click again to discard*, and anything else you touch cancels that. While the search is still running the footer offers **Stop searching** instead: one press, no confirmation.

A plan is a download and nothing more: it never changes a title's tracking. Episodes it can't find stay missing until you **Search again** — unless the show has **Auto-grab** on in your [Watchlist](Watchlist), in which case [release tracking](Release-Tracking) already wants every episode you're missing and keeps looking on its own.

Plans created by release tracking itself (when your Download button default is *Manually select release* — see [Release Tracking](Release-Tracking#automatic-downloads)) appear on this page as ready drafts awaiting your approval, with the same modal to steer them. A draft row opens with a click anywhere on it.

Drafts also arrive from **Download** on the [Watchlist](Watchlist#what-happens-after-download), [Feed](Social#feed) and [Friends](Social#friends) tabs. Under the default planning mode (*Manually select release*) the plan opens here as soon as the search has started, with the same board to steer it. Under *Auto-select best release* (Settings → Acquisition → Download button) a clean plan commits itself and parks here only when something needs your decision. The episode picker's **Download** is the same split button as the title's: its main segment performs the mode you pressed Download with (your default, unless you chose the other from the chevron), and its own chevron offers the other. Under manual selection it opens the plan's board; under auto-select it starts the search and lands you on Activity. **Clear selected** beside the presets empties the selection. Whenever a draft is waiting, the **Incoming** entry in the sidebar shows the count — the same pill the Review and Status entries use for things waiting on you. It stays until you approve or discard the draft.

## Pursuits

Every approved plan and every release-mode grab becomes a **pursuit** — a tracked download with live queue status, a timeline, and intervention controls (swap release, cancel). Cancel asks twice — the first press arms the button and relabels it *Click again to cancel*, and anything else you touch cancels that. Cancelling a pursuit also stops its in-flight downloads in your download client (partial data is deleted; anything already imported into your library stays). The same cleanup applies when a release is *replaced*: swap to an alternative release — or let Media Centaur abandon a dead one (no seeders) and search again — and the old download is removed from your client rather than lingering there ownerless. The lifecycle from grab to library is described in [Prowlarr Integration → How a grab completes](Prowlarr-Integration#how-a-grab-completes).

Each download shows where it is: a short row of steps (fetch, download, verify, unpack, move for usenet; metadata, download for torrents) with the current step lit, the step's name, and a bar that fills when the client reports a figure and slides when it is working without one. **Other downloads** lists jobs in your clients that no pursuit claims, drawn the same way.

Each live download on the Activity tab carries its own ✕, and so does every row under **Other downloads**. Both ask twice the same way. They remove that single download and its partial data from your download client, and close the release attempt it belonged to so the pursuit stops waiting on it. They don't end the pursuit itself — use the pursuit's own **Cancel** for that.

A multi-episode plan is **one** pursuit with a board showing each episode's progress — a season pack downloads as a single unit covering all of them. As files arrive, each one checks off exactly its own episode; the pursuit completes only when everything you asked for has landed.

When a pursuit needs you to pick a release — you asked for alternatives, or it ran out of attempts — the list on its card holds only releases that contain the episode it is chasing, found with the same searches the plan runs: the episode's own term first, then its season and the whole show. A season pack or a complete-series release is labelled as one, because picking it downloads the whole pack; for a multi-episode pursuit, a pack also covers every other episode of the pursuit it contains, and their own searches stop. A pursuit that has searched for a week without finding the episode on its own looks for a pack once before giving up, and if one has it the card says so: **Only a pack has this episode. Picking it downloads the whole pack.**

## Related

- **[Prowlarr Integration](Prowlarr-Integration)** — required setup, grab lifecycle.
- **[Release Tracking](Release-Tracking)** — automatic downloads for tracked shows.
- **[Download Clients](Download-Clients)** — queue view drivers.
