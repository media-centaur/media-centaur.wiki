# Searching & Downloading

Searching for releases and downloading happens on the **Downloads** page (`/downloads`, in the sidebar's Watch group). Finding a *title* happens one page up, on [Discovery](Discovery): you choose there, and Downloads is where what you chose is fetched. The page is always in the sidebar; its features — release search, plans, grabs, the history — appear once [Prowlarr](Prowlarr-Integration) and a download client pass their connection tests. Until then the page says so and offers the way to Settings → Acquisition. `/incoming`, the page's old address, is gone as of v2.4.0 and does not redirect.

The page opens with the release search box; below it, two tabs hold everything else:

| Tab | What's there |
|---|---|
| Activity | What's moving now: draft plans awaiting your approval (durable across reloads), live downloads with where each one is, and jobs in your download client that nothing here started (**Other jobs**). The page opens here |
| History | The archive of finished downloads, grouped under date headers (Today, Yesterday, This week, then by month) with Failed / Cancelled / Succeeded filters and a title search. It opens on the past week — or widens to the past month or quarter on its own when recent activity is sparse, so the first view is never near-empty — and **Show older** at the bottom walks further back. Filters and search always cover the whole archive, not just what's loaded |

Starting a download from anywhere points the sidebar's **Downloads** entry at Activity, where the download appears: right away if you are on the page, and the next time you open it from the sidebar otherwise, until you pick another tab there. A small warning glyph appears beside the tabs when something needs you: a drive running low on space, Prowlarr unreachable, or indexers sitting out after failed searches. Hover it for the details — per-drive usage bars, which indexer and when it retries. While everything is healthy the glyph is absent.

The acquisition side revolves around three ideas: the **release search**, **download plans**, and **downloads**.

## The search box

The box at the top of the page is the release-name search, for when you know exactly what you're looking for: type a release name and press Enter to search your indexers directly; matching releases list below, grouped by query, pick one to grab it. It supports brace expansion — `Show S0{1,2}` runs both searches at once — and the line under the box shows the syntax and how many searches your query expands to. While a search owns the page the tabs and their content step aside; whenever the box has text in it, an ✕ at its right edge clears the search — box, results and all — and so does **Clear search** under the results.

To find a *title* — a movie or a show by name, to download or to put on your watchlist — use the search at the top of [Discovery](Discovery).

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

When you press **Download** on a title — on Discovery, in the Library, on a friend's row — the plan opens in a modal here:

- Every wanted unit is listed with the release the planner assigned it — or marked unfound if nothing acceptable exists yet.
- You can steer before committing: swap a unit to a different release, or exclude a release everywhere and let the planner re-solve.
- **Options** opens the swap picker: the release you currently have leads the list marked **Current**, alternatives the searches have already seen follow — pick one to swap and re-solve immediately. Because the search stops as soon as everything is covered, the picker can start sparse or empty — **Find more** runs that span's own searches on demand and fills it (already-fresh searches are reused, so it's cheap).
- **Click an episode cell** to drop that episode from the plan; click it again to put it back. A dropped episode is struck through on the grid, stops counting toward what the plan wants, and the planner re-solves without it — the way to say "get the rest of the season, not this one" after the board has been built.
- **✕** on a release row removes it: the release is excluded from the whole plan and the planner re-solves without it. Don't want the all-in-one pack at all? Remove it and the next search drills down to season packs instead.
- **Overlap warnings.** Swapping one episode to its own release while a pack still covers that span means the pack would download those episodes anyway — duplicate data. The board flags this ("they'd download twice") with a one-click fix that removes the containing pack and re-solves, keeping your narrower choice.
- **Approve plan** sends every assigned release to your download client as one tracked download. The footer beside it shows what you're approving: coverage, release count, total size. Approving closes the plan and puts you back on **Activity**, where the download appears as an in-flight row — it proceeds on its own, and the row is there to click into when you want the detail.
- **Add to watchlist** appears in the footer when the plan found nothing at all — the place Approve would be. One press puts the title on your [Watchlist](Watchlist); the footer then reads *On your watchlist*, and the tracking switches (**Track release dates**, so its next release shows on the row) are in the title's view. A plan that found some of what you wanted keeps Approve and offers no shortcut.
- **Discard** (on a ready plan) drops the proposal — nothing was grabbed. It asks twice: the first press arms the button and relabels it *Press again to discard*, and anything else you touch cancels that. While the search is still running the footer offers **Stop searching** instead: one press, no confirmation.

A plan is a download and nothing more: it never changes a title's tracking. Episodes it can't find stay missing until you **Search again** — unless the show has **Auto-grab** on in your [Watchlist](Watchlist), in which case [release tracking](Release-Tracking) already wants every episode you're missing and keeps looking on its own.

Plans created by release tracking itself (when your Download button default is *Manually select release* — see [Release Tracking](Release-Tracking#automatic-downloads)) appear on this page as ready drafts awaiting your approval, with the same modal to steer them. A draft row opens with a click anywhere on it.

Drafts also arrive from **Download** on a [Discovery](Discovery) tile or its hero, on a title's page from your [Watchlist](Watchlist#what-happens-after-download), and on the [Feed](Social#feed) and [Friends](Social#friends) tabs. Under the default planning mode (*Manually select release*) the plan opens here as soon as the search has started, with the same board to steer it. Under *Auto-select best release* (Settings → Acquisition → Download button) a clean plan commits itself and parks here only when something needs your decision. The episode picker's **Download** is the same split button as the title's: its main segment performs the mode you pressed Download with (your default, unless you chose the other from the chevron), and its own chevron offers the other. Under manual selection it opens the plan's board; under auto-select it starts the search and lands you on Activity. **Clear selected** beside the presets empties the selection. Whenever a draft is waiting, the **Downloads** entry in the sidebar shows the count — the same pill the Review and Status entries use for things waiting on you. It stays until you approve or discard the draft.

## Downloads

Every approved plan and every release-search grab becomes a **download** — a tracked goal with live queue status, a History of what happened, and controls (pick a different release, cancel). It is not one job at your client: a download outlives any one release, and a series download covers every episode you asked for. **Cancel download** asks twice — the first press arms the button and relabels it *Press again to cancel*, and anything else you touch cancels that. Cancelling a download also stops its jobs in your download client (partial data is deleted; anything already imported into your library stays). The same cleanup applies when a release is *replaced*: swap to an alternative release — or let Media Centaur abandon a dead one (no seeders) and search again — and the old download is removed from your client rather than lingering there ownerless. The lifecycle from grab to library is described in [Prowlarr Integration → How a grab completes](Prowlarr-Integration#how-a-grab-completes).

Each download shows where it is: a short row of steps (fetch, download, verify, unpack, move for usenet; metadata, download for torrents) with the current step lit, the step's name, and a bar that fills when the client reports a figure and slides when it is working without one. **Other jobs** lists jobs in your download client that nothing here started, drawn the same way.

Each job on the Activity tab carries its own ✕, and so does every row under **Other jobs**. Both ask twice the same way. They remove that single job and its partial data from your download client, and close the release it belonged to so the download stops waiting on it. They don't end the download itself — use its own **Cancel download** for that.

A release your download client can't finish — usenet articles missing, a torrent with no seeders — is thrown away and the next-best release tried in its place. Each one counts as an attempt, and after four failed releases for an episode the download gives up on it rather than grabbing again and again. A download that gave up on something, or that you cancelled part-way, shows **Search again** in its window: it plans the episodes that never arrived as a fresh download, skipping every release already tried for them, so it only ever picks up releases that are new since. If nothing new has appeared, the plan says so. Pressing **Download** on the title does the same skipping. With **Auto-grab** on, an episode it gave up on stays wanted, and release tracking looks again on its own, less and less often (see [Release Tracking](Release-Tracking)).

A multi-episode plan is **one** download with a coverage board showing each episode — Landed, Trying, Needs a pick, Gave up or Cancelled — grouped by season. A season pack is a single release covering all of them. As files arrive, each one checks off exactly its own episode; the download is done only when everything you asked for has landed.

When a download needs you to pick a release — you asked for alternatives, or it ran out of attempts — the list on its card holds only releases that contain the episode it is chasing, found with the same searches the plan runs: the episode's own term first, then its season and the whole show. A season pack or a complete-series release is labelled as one, because picking it downloads the whole pack; for a series download, a pack also covers every other episode of the download it contains, and their own searches stop. A download that has searched for a week without finding the episode on its own looks for a pack once before giving up, and if one has it the card says so: **Only a pack has this episode. Picking it downloads the whole pack.**

## Related

- **[Prowlarr Integration](Prowlarr-Integration)** — required setup, grab lifecycle.
- **[Release Tracking](Release-Tracking)** — automatic downloads for tracked shows.
- **[Download Clients](Download-Clients)** — queue view drivers.
