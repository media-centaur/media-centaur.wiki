# Searching & Downloading

The **Download** page (sidebar, once [Prowlarr](Prowlarr-Integration) is configured) is where you find new things and watch them arrive. It revolves around three ideas: the **search box**, **download plans**, and **pursuits**.

## The search box

The hero search at the top of the page has two modes:

- **Media mode** (default) asks *"What do you want to watch?"* Typing searches TMDB; results show the title, year, and tags like **In library** or **Tracked**. Picking a title starts a **download plan** for it.
- **Release mode** is the raw release-name search for when you know exactly what you're looking for. The box flips to a query form that searches your indexers directly and lists matching releases below; pick one to grab it. Supports brace expansion — `Show S0{1,2}` runs both searches at once.

The toggle between modes lives inside the search card.

## Download plans

A plan is Media Centaur's proposal for how to get a title: which episodes (or which movie), and which release for each. For a TV season that means the planner weighs individual episodes against season packs and proposes the cheapest sensible combination.

When you pick a title in media mode, the plan opens in a modal:

- Every wanted unit is listed with the release the planner assigned it — or marked unfound if nothing acceptable exists yet.
- You can steer before committing: swap a unit to a different release, or exclude a release everywhere and let the planner re-solve.
- **Approve & grab** sends every assigned release to your download client as one tracked download (a *pursuit*).
- **Discard** drops the proposal — nothing was grabbed.

Two handoffs connect plans to [Release Tracking](Release-Tracking):

- **Track these later** — when some episodes can't be found yet, one click hands the missing ones to release tracking, which keeps watching indexers and grabs them when they appear.
- **Grab future episodes** — a toggle on the plan; when the download completes, the show is added to release tracking so future episodes arrive automatically.

Plans created by release tracking itself (in **Ask first** mode — see [Release Tracking](Release-Tracking#automatic-downloads)) appear on this page as ready drafts awaiting your approval, with the same modal to steer them.

## Pursuits

Every approved plan and every release-mode grab becomes a **pursuit** — a tracked download with live queue status, a timeline, and intervention controls (swap release, cancel). Cancelling a pursuit also stops its in-flight downloads in your download client (partial data is deleted; anything already imported into your library stays). The lifecycle from grab to library is described in [Prowlarr Integration → How a grab completes](Prowlarr-Integration#how-a-grab-completes).

A multi-episode plan is **one** pursuit with a board showing each episode's progress — a season pack downloads as a single unit covering all of them.

## "Watching for N releases…"

A quiet line near the top of the page counts the episodes and movies release tracking is still watching indexers for — aired, wanted, but not yet available anywhere. They're intentionally *not* shown as downloads (nothing is downloading); the link takes you to [Upcoming](Release-Tracking), which owns the waiting state.

## Related

- **[Prowlarr Integration](Prowlarr-Integration)** — required setup, grab lifecycle.
- **[Release Tracking](Release-Tracking)** — automatic downloads for tracked shows.
- **[Download Clients](Download-Clients)** — queue view drivers.
