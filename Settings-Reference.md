# Settings Reference

Most of Media Centaur is configured inside the app on the **Settings** page. Changes apply immediately and persist to the SQLite database — no restart needed.

[![Settings](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/settings-overview.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/settings-overview.png)

> The only settings that still live in the TOML file are `port` and `database_path` — the two keys needed before the database opens — plus a one-time `media_dirs` seed that is imported on first boot and managed here afterwards. Everything else is here. See [Configuration File](Configuration-File).

## Settings sections

The Settings page is organised into four groups in the sidebar:

- **Operational** — System (version, updates, database, service control), Services.
- **General** — Preferences, Controls.
- **Media** — Library, TMDB, Acquisition, Media Import, Playback, Language.
- **Infrastructure** — Maintenance, Danger Zone.

Open each section by clicking the corresponding sidebar entry. The URL updates with `?section=<id>` so you can link directly to any tab (e.g. `/settings?section=system`).

### System

Version / build info, database stats, and — when running under systemd — a **Service** card with Restart and Stop buttons. Also includes an **Integrations** readout showing the readiness of TMDB, Prowlarr, Download Client, and mpv at a glance (green / amber / red).

The **Updates** card is the place to check for and install a new version by hand: press **Check for updates**, and if one is available press **Update now**. Updates are published on GitHub; Media Centaur downloads, verifies, and installs each release in place, then restarts to finish — usually under a minute, with your library and settings preserved. The same card carries the automation preferences:

- **Automatically check for updates** (default on) — poll GitHub for new releases in the background. Turn it off to check only when you press **Check for updates**.
- **Check every (minutes)** (default 360, minimum 15) — how often the background check runs. Media Centaur asks the GitHub Releases API whether a newer version exists. GitHub allows roughly 60 unauthenticated requests an hour from your network, so checking more often than every 15 minutes risks temporary rate-limiting with no benefit — releases are infrequent. The card shows when it last checked.
- **Install updates automatically** (default off) — when a new version is found, download and install it without asking; the app restarts to finish. If something is playing, the update waits until playback ends, so your session is never interrupted. Leave it off to review the release and press **Update now** yourself.

The Health Check card has a **Run setup tour** button that opens the [Setup Tour](First-Run#setup-tour) — useful when you've added a new dependency and want to walk through the path-detection / connection-test flow without hunting through individual sections.

> **Note for dev builds:** Update checking is inactive in dev builds. Upgrade dev builds by rebuilding from source.

### Services

- **File watching** — enable / disable detection of new files across all media directories.
- **Media import** — enable / disable identifying new files and adding them to the library.
- **Artwork downloads** — enable / disable the background artwork downloader.
- **Auto-grab** — pause / resume all automated acquisition work. When paused, release tracking stops planning and grabbing, and in-flight searches stop retrying; manual grabs from the Incoming page keep working. Useful for running a passive dev/test instance alongside your real one without competing for searches. (This is the global pause switch — for per-behaviour control see the **Default mode** under Acquisition below.)

Each toggle takes effect immediately and persists across restarts.

### Preferences

- **Spoiler-free mode** — hide episode titles, descriptions, and thumbnails for unwatched episodes (and season 2+ episodes of shows you haven't started). Toggle on/off anytime.
- **Show titles below posters** (default on) — the title and year caption under each poster in the Library grid. Turn it off for a clean wall-of-posters view.
- **Play button on cards** (default on) — the play button that appears when you hover a card with the mouse, starting playback in one click. Turn it off to make the detail page the only route from a card to Play.
- **Auto-play next episode** (default on) — when a TV episode ends, the next one starts in the same player window, and a **Next Episode** button appears in mpv while the credits roll. Turn it off to stop playback at the end of every episode. Takes effect at the next episode boundary — no restart needed.
- **Letterboxd links** (default on) — movie pages carry a small Letterboxd button beside the Manage cog, opening the film's Letterboxd page in a new tab — log a diary entry or read ratings there. Movies only; Letterboxd doesn't cover TV. No Letterboxd account or API key is involved — it's a plain link.
- **Discovery** (default off) — shows the Discovery page in the sidebar; its Watchlist tab is documented at [Watchlist](Watchlist), and its Feed and Friends tabs — what your friends review and want to watch, and what each friend is watching and listing — at [Social](Social). Your identity and relays are on the **Social** section of Settings, which is always shown. The feature is an early preview and may still change shape, so it's opt-in. Only the sidebar entry and the **Review** control on movie and series pages are affected: `/discovery` stays reachable by URL, the bookmark controls stay in place, and saved titles, relays and friends are kept either way.
- **Apps** (default off) — shows the [Apps](Apps) launcher in the sidebar. Only the sidebar entry is affected: `/apps` stays reachable by URL, and apps you've added are kept either way.
- **Interface scale** — adjust the interface size in 5% steps, from 70% to 200%. The interface already sizes itself to your screen automatically, so every screen starts at 100% ("as designed") regardless of resolution — this setting multiplies on top, for sitting further away, fitting more on screen, or personal taste. **Reset** returns to 100%. Browser zoom still works independently. The change applies instantly, no restart.

### Controls

Remap every keyboard and gamepad binding. Each row has separate KEY and PAD columns — click the pencil icon to listen for a new key or pad button, click the X to clear a binding. Choose **Xbox** or **PlayStation** glyph style at the top. Reset per-category or all at once; **Reset all** arms on the first press and resets on the second. New bindings take effect immediately without reload. See [Keyboard & Gamepad](Keyboard-and-Gamepad).

### Library

[![Library settings](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/settings-library.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/settings-library.png)

- **Media Directories** — directories Media Centaur monitors for video files. Add, edit, or remove entries via the dialog. Each entry can have an optional display name and a custom images directory (artwork cache location). Changes take effect live.
- **Scan now** — force a full re-scan of every media directory. Useful after bulk file moves.
- **Excluded Directories** — specific paths (and their subtrees) inside a media directory that are never scanned. To ignore folders by name wherever they appear, see **Media Import → Ignored folder names**. Add via the dialog; remove with the trash button on the row, which takes effect at once and asks nothing (re-add the path to undo it). Changes apply immediately — no restart.
- **File absence TTL** — how many days to retain library records for files on disconnected or unmounted drives before cleaning them up (default 30). Explicitly deleted files are removed immediately regardless.
- **Recent changes window (days)** — how many days back the "Recently added" view considers.
- **Data directory** — where Media Centaur keeps app-managed files that are not part of your library: artwork for tracked-but-not-owned titles, cached TMDB and app art, and the width derivatives the pages serve. Defaults to the folder the database lives in. Changing it does not move existing files.

### TMDB

[![TMDB settings](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/settings-tmdb.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/settings-tmdb.png)

One connection row (see [Connection rows](#connection-rows) under Acquisition for how every row works). Its form has one field:

| Field | Notes |
|---|---|
| **API key** | Get one at [themoviedb.org](https://www.themoviedb.org/settings/api); see [TMDB API Key](TMDB-API-Key). Leave blank on a later save to keep the stored key. |

A passing test is required before TMDB-dependent features appear (Rematch, Review → Search TMDB, Track New Releases).

### Social

Your identity, relays and sharing choices for the friends network — see [Social](Social) for the whole feature. The friends themselves are managed on **Discovery → Friends**. This section is always shown; the **Discovery** preference only gates the sidebar entry and the Review control.

- **Your identity** — the `npub1…` key friends add you by, with **Copy**. It is created the first time you open this section (or the first time you review a title). Expand **Secret key** to **Show secret key** and copy the `nsec1…` backup, or paste another one into **Replace with another secret key** and press **Replace identity** twice to move an identity here.
- **Relays** — the servers your activity is published to and read from, each with its live state (**Connecting**, **Connected**, **Synced**, **Not connected**, **Rejected**) and the last error. **Synced** means the relay has answered your feed request, so it serves your key; **Connected** without it means the socket is up but the relay has not yet answered (or closed the feed — the reason is beside the row). The same rows, with how long each relay has been in its state, when it retries, and when it was last heard from, are under **Status → Social**. **Add relay** takes a `wss://` or `ws://` address; **Remove** drops it. Each relay is a connection row: its dot is green while connected or synced, grey while connecting, red when not connected or rejected.
- **Sharing** — which of your acts your friends see. Reviewing always shares; these two are off by default.
  - **Share what you watch** (default off) — sends a watched message when you finish a movie or an episode.
  - **Share your watchlist** (default off) — a title you list is shared with your friends; one you drop is withdrawn.

  Each shares from the moment it is switched on; what was sent before stays until you delete it from your own card on **Discovery → Friends**. See [Social → Sharing what you watch and track](Social#sharing-what-you-watch-and-track).

### Acquisition

Five cards. The first two hold **connection rows**; the other three hold settings that save the moment you change them (there is no Save button outside a row's form).

#### Connection rows

Prowlarr, the torrent client and the usenet client are each one row: a state dot, the name, the address (a link to that service's own web UI), what credential is stored ("API key set", "admin · password set"), the state, and the row's actions. The form only appears when you open it.

| State | Meaning | Actions |
|---|---|---|
| **Not configured** | Nothing stored for this connection. | **Set up** opens the form. |
| **Not tested** | Stored, but not tested since it was last saved. | **Test**, **Edit** |
| **Testing…** | A test is running. | **Edit** |
| **Connected · tested N ago** | The last test passed. | **Test**, **Edit** |
| **Unreachable** (Prowlarr, TMDB) · **Unreachable or auth failed** (torrent) · **Unreachable or bad API key** (usenet) | The last test failed. | **Test**, **Edit** |
| **Detected from Prowlarr, not saved** | **Detect from Prowlarr** found this client; nothing is stored yet. | **Review** opens the form pre-filled; **Dismiss** drops the detection. |

**Test** re-runs the connection test on the stored values. A test started from the setup tour counts the same way.

Inside the form: **Cancel** (or Escape) closes it unchanged; **Save** stores the fields and closes it, and the row reads *Not tested* until you test again; **Save and test** stores the fields first, then tests — if the test fails the form stays open with what you typed. A client slot's form also has **Remove client**, which empties the slot. Opening one row's form closes any other.

**Search**

| Row | Form fields |
|---|---|
| **Prowlarr** | **Address** (e.g. `http://localhost:9696`); **API key** (Prowlarr → Settings → General → Security → API Key). |

The Incoming page's download features and Release Tracking's grab buttons stay hidden until Prowlarr's test passes.

**Download clients**

[![Download client settings](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/settings-download-clients.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/settings-download-clients.png)

| Row | Form fields |
|---|---|
| **Torrent client** (qBittorrent) | **Client**; **Address** (e.g. `http://localhost:8080`); **Username**; **Password**. |
| **Usenet client** (SABnzbd) | **Client**; **Address** (e.g. `http://localhost:8085`); **API key** (SABnzbd → Config → General → API Key). |

- **Detect from Prowlarr** (on the card, available once Prowlarr is stored) reads Prowlarr's configured download clients and puts each on its slot's row as *Detected from Prowlarr, not saved*. Prowlarr never returns credentials: press **Review**, enter the password or API key, check the address (Prowlarr often reports a Docker-internal hostname such as `qbittorrent:8080` that only resolves inside the container network), then **Save and test**.
- One client per protocol: Prowlarr routes each grab by the indexer's protocol, and the Incoming page shows both clients' queues merged. Incoming's download features appear once Prowlarr plus at least one client have passing tests; the page itself is always in the sidebar.
- The address on the row opens the client's own web UI, where per-job details Media Centaur doesn't mirror live (such as the full log of a failed SABnzbd repair).

**Download button** (its control appears once Prowlarr's test passes; until then the card says so)

What the **Download** button does on a title you don't own yet — on the Discovery page's title view and on Incoming. The button performs the chosen mode; its menu carries the other one.

| Setting | Options | Default |
|---|---|---|
| **Default action on a title you don't own yet** | *Manually select release* — the search runs and its plan opens on Incoming, where you swap releases, exclude episodes, and approve. *Auto-select best release* — a clean plan (every episode found at your quality preference) starts downloading without asking; anything that needs a decision parks on Incoming. | Manually select release |

**Auto-acquisition** (its rows appear once Prowlarr's test passes; until then the card says so)

Applied when a tracked title's release appears — see [Release Tracking → Automatic downloads](Release-Tracking#automatic-downloads). A title's own tracking controls take precedence.

| Setting | Options | Default |
|---|---|---|
| **When a release appears** | *Grab it* — plan and grab automatically. *Ask first* — the plan parks on Incoming until you approve it. *Notify only* — tracking is informational; nothing is grabbed. | Grab it |
| **Highest resolution** | *4K* or *1080p*. The best release available at the time is taken right away; nothing found at the highest resolution falls back to 1080p. Below 1080p a release is taken only when the title's own lower-quality acceptance is on. | 4K |
| **Within a resolution** | *Best fidelity* — remux, then WEB-DL, then BluRay encode and DVD rip, then WEBRip/HDTV; expect large files (a 1080p remux commonly runs 25–30 GB). *Save space* — BluRay encodes and DVD rips, then WEB-DL, then WEBRip/HDTV, with remux as the last resort. Nothing is ever excluded by this setting. | Best fidelity |
| **Season packs** | 5–100 % in steps of 5. A season or series pack is taken only when you want at least this share of the episodes it contains; below it, episodes are grabbed one by one and an over-broad pack is offered as a one-click choice on the plan rather than grabbed for you. | 75 % |
| **Search attempts** | 1–50. Failed search cycles before a release is given up on. | 12 |

**Release tracking**

| Setting | Options | Default |
|---|---|---|
| **Check TMDB for new release dates** | 1, 2, 3, 4, 6, 8, 12 or 24 hours. A change applies after the current cycle finishes. | 6 h |

See [Prowlarr Integration](Prowlarr-Integration) and [Download Clients](Download-Clients).

### Media Import

- **Extras folder names** — folder names found within your media treated as bonus-feature containers (`Extras`, `Featurettes`, `Special Features`, etc.). Files inside link to the parent movie as extras.
- **Ignored folder names** — folder names ignored wherever they appear within your media (e.g. `Sample`). To exclude a specific path, use **Library → Excluded Directories**.
- **Auto-approve threshold** — confidence score (0.0–1.0, default 0.85) above which TMDB matches go to the library automatically; lower-scoring matches wait in the [Review Queue](Review-Queue). Lower = more permissive.
- **Artwork resolution** — the resolution background artwork (backdrops) is downloaded at: **4K** (3840×2160) for the sharpest full-screen background art on high-resolution displays, or **1080p** (1920×1080) for smaller downloads on 1080p displays or systems with limited disk. Applies to newly downloaded artwork; existing artwork keeps its current size until it's refreshed. Posters and thumbnails are always stored at a size suited to how they're displayed, so this setting only affects full-screen background art.

The **Media import** toggle lives under **Services**, not here.

### Playback

- **mpv path** — absolute path to your mpv binary (default `/usr/bin/mpv`).
- **ffprobe path** — absolute path to your ffprobe binary (default `/usr/bin/ffprobe`). Used to detect embedded subtitle tracks in video containers. If ffprobe is missing or the path is wrong, embedded-subtitle detection is skipped silently and only sidecar subtitle files are surfaced.
- **Socket directory** — where mpv IPC sockets live (default `/tmp`).
- **Socket timeout** — how long to wait for mpv to open its IPC socket on launch (default 5000 ms).

### Language

The policy that picks audio and subtitle tracks automatically at playback. See **[Playback → Language & subtitle preferences](Playback#language--subtitle-preferences)** for how it behaves and how per-title overrides work.

- **Languages you understand** — a searchable, ordered list of the languages you can follow without subtitles, most-preferred first. Type a name (or code) and pick it to add a chip; reorder with the up/down arrows; remove with ×. This list **saves as you edit** — there's no Save button for it. It drives audio selection and the subtitle-language fallback.
- **Audio preference** — which audio track to prefer: *original language first* (subtitles do the work), *my languages first* (prefer dubs in a language you understand), or *no preference*.
- **Show subtitles** — *only when you don't understand the audio* (the default), *always*, or *never*.
- **Subtitle language** — pick subtitles in *one of your languages*, or *match the audio* (handy for language learning).
- **Subtitle style** — *standard*, or *prefer SDH* (deaf / hard-of-hearing tracks when present).
- **Forced subtitles** — whether to also pull in "forced" subtitles for foreign-dialog scenes when the rest of the audio is understood: *fill gaps* (default), *always*, or *never*.

The audio/subtitle preferences save with their **Save** button; the language list saves instantly. Everything is stored in the database and applies the moment you save — no restart. Individual shows and movies can override this policy; see Playback.

### Maintenance

Recoverable repair actions for the library's metadata and cached artwork — every action here is safe to re-run.

- **Repair missing images** — finds image rows referenced in the database but absent on disk and re-queues each one for download from TMDB.
- **Re-fetch backdrops** — re-downloads every backdrop at the current [Artwork resolution](#media-import) and clears the old cached copies to reclaim disk space. Use it after changing the resolution to bring your existing artwork in line with the new setting (changing the setting also triggers this automatically). Only backdrops are re-fetched — posters and thumbnails are left as they are.
- **Refresh movie credits** — backfills cast, crew (director, writers, composer, etc.), IMDb ids, and missing detail fields (genres, status, tagline, and similar) for movies whose import didn't capture them — including movies that are part of a collection, which older versions imported without credits. Shown on the *Cast* view of the movie detail modal. Skips movies that already have credits.
- **Refresh series credits** — backfills creators, aggregate cast (across all seasons) with per-person episode counts, per-episode cast membership, and IMDb ids for TV series imported before the current Cast view existed. Shown on the *Cast* view of the series detail modal. Skips series whose credits already carry episode counts; older imports are re-fetched once to pick them up.
- **Refresh episode lists** — asks TMDB which episodes each season contains and stores the list, including episodes you have no file for. A season's episode list is what lets a series' *Episodes* view tell an episode you're missing from one that hasn't aired yet — a missing one is a dim row you can click to download, an unaired one shows its air date instead. Only seasons you don't already have in full are checked, so re-running is cheap. Seasons imported before this shipped carry no list until you run it; until then their gaps aren't shown.
- **Re-derive bonus-feature names** — re-reads each bonus feature's name from its file path, healing names left blank or wrong by an earlier naming bug. A badge shows how many names are currently blank. It re-reads from disk only — no internet access — and is safe to run anytime; it also picks up naming improvements shipped in an update. This same repair runs automatically in the background each time the app starts, so in most cases you never need the button.

- **Refresh image cache** — deletes all cached artwork and re-downloads from TMDB. May take a while on large libraries. The button arms on the first press and runs on **Confirm**. To refresh just one title instead, use **Refresh artwork** in that title's Manage view (see [Browsing Your Library](Browsing-Your-Library)).

### Danger Zone

Destructive actions that cannot be undone.

- **Clear database** — permanently deletes every entry, file, image, and watch progress record. Your video files are untouched, and a rescan re-imports them, but your watch history and any matches you corrected by hand do not come back. Opens a confirmation you have to answer: Escape and clicking outside it both do nothing, so only **Clear database** or **Cancel** closes it.

## Settings edited outside the UI

The only settings that live in `~/.config/media-centaur/media-centaur.toml` are:

- `port`
- `database_path`

See [Configuration File](Configuration-File) for the full TOML reference.

## Passwords are UI-only

The download-client password is **never** read from the TOML file, by design. It must be set in the Settings page. This prevents accidental commits to dotfiles or inclusion in config backups.
