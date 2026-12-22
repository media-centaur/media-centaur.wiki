# Settings Reference

Most of Media Centaur is configured inside the app on the **Settings** page. Changes apply immediately and persist to the SQLite database — no restart needed.

[![Settings](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/settings-overview.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/settings-overview.png)

> The only settings that still live in the TOML file are `port` and `database_path` — the two keys needed before the database opens — plus a one-time `media_dirs` seed that is imported on first boot and managed here afterwards. Everything else is here. See [Configuration File](Configuration-File).

## Settings sections

The Settings page is organised into four groups in the sidebar:

- **Operational** — System (version, updates, database, service control), Services.
- **General** — Preferences, Feature Flags, Profiles, Controls, Players.
- **Media** — Library, TMDB, Acquisition, Media Import, Playback, Language.
- **Infrastructure** — Maintenance, Danger Zone.

Open each section by clicking the corresponding sidebar entry. The URL updates with `?section=<id>` so you can link directly to any tab (e.g. `/settings?section=system`).

### System

Version / build info, database stats, and — when running under systemd — a **Service** card with Restart and Stop buttons. Also includes an **Integrations** readout showing the readiness of TMDB, Prowlarr, Download Client, and mpv at a glance (green / amber / red).

The **Updates** card is the place to check for and install a new version by hand: press **Check for updates**, and if one is available press **Update now**. Updates are published on GitHub; Media Centaur downloads, verifies, and installs each release in place, then restarts to finish — usually under a minute, with your library and settings preserved. The same card carries the automation preferences:

- **Automatically check for updates** (default on) — poll GitHub for new releases in the background. Turn it off to check only when you press **Check for updates**.
- **Check every** (default 6 h) — a stepper over 15 min, 30 min, 1 h, 2 h, 4 h, 6 h, 12 h and 24 h; how often the background check runs. GitHub allows roughly 60 unauthenticated requests an hour from your network, so nothing below 15 minutes is offered — releases are infrequent. The row shows when it last checked.
- **Install updates automatically** (default off) — when a new version is found, download and install it without asking; the app restarts to finish. If something is playing, the update waits until playback ends, so your session is never interrupted. Leave it off to review the release and press **Update now** yourself.

Every card's controls save the moment you change them. The Health check card has a **Run setup tour** button that opens the [Setup Tour](First-Run#setup-tour) — useful when you've added a new dependency and want to walk through the path-detection / connection-test flow without hunting through individual sections.

> **Note for dev builds:** Update checking is inactive in dev builds. Upgrade dev builds by rebuilding from source.

### Services

- **File watching** — enable / disable detection of new files across all media directories.
- **Media import** — enable / disable identifying new files and adding them to the library.
- **Artwork downloads** — enable / disable the background artwork downloader.
- **Auto-grab** — pause / resume all automated acquisition work. When paused, release tracking stops planning and grabbing, and in-flight searches stop retrying; manual grabs from the Downloads page keep working. Useful for running a passive dev/test instance alongside your real one without competing for searches. (This is the global pause switch — for per-behaviour control see the **Default mode** under Acquisition below.)

Each toggle takes effect immediately and persists across restarts.

### Preferences

- **Spoiler-free mode** — hide episode titles, descriptions, and thumbnails for unwatched episodes (and season 2+ episodes of shows you haven't started). Toggle on/off anytime.
- **Show titles below posters** (default on) — the title and year caption under each poster in the Library grid. Turn it off for a clean wall-of-posters view.
- **Play button on cards** (default on) — the play button that appears when you hover a card with the mouse, starting playback in one click. Turn it off to make the detail page the only route from a card to Play.
- **Auto-play next episode** (default on) — when a TV episode ends, the next one starts in the same player window, and a **Next Episode** button appears in mpv while the credits roll. Turn it off to stop playback at the end of every episode. Takes effect at the next episode boundary — no restart needed.
- **Ask after finishing a title** (default on) — when you close mpv after finishing a movie, or the latest episode of a show, its page opens with **Review**, **Delete** and **Done**. For a show that's still airing it says you're caught up and offers **Track release dates** in place of Delete. Turn it off to return to the page exactly as you left it.
- **Letterboxd links** (default on) — movie pages carry a small Letterboxd button beside the Manage cog, opening the film's Letterboxd page in a new tab — log a diary entry or read ratings there. Movies only; Letterboxd doesn't cover TV. No Letterboxd account or API key is involved — it's a plain link.
- **Interface scale** — adjust the interface size in 5% steps, from 70% to 200%. The interface already sizes itself to your screen automatically, so every screen starts at 100% ("as designed") regardless of resolution — this setting multiplies on top, for sitting further away, fitting more on screen, or personal taste. **Reset** returns to 100%. Browser zoom still works independently. The change applies instantly, no restart.

### Feature Flags

Optional parts of the app, one switch each. A feature that is off has no sidebar entry, no Settings section (its address shows the feature is off, with **Turn on**), no controls on other pages, and runs nothing — its background processes stop when you switch it off and start again when you switch it on, with no restart.

| Feature | Default | What it is |
|---|---|---|
| **Social** | on | Friends' reviews, watched titles and listings over Nostr relays, and the [Social](Social) page. Off, the Social section, the Social page, the **Review** control on movie and series pages, and the relay connections are all off. |
| **Remote players** | on | TVs and other devices on your network paired with this install, and the pages they play from. Off, the Players section is hidden and no device but this computer is admitted: a paired TV lands on a pairing page that says the feature is off. |
| **Downloads** | on | Enables the user interface for downloading: the [Downloads](Searching-and-Downloading) page, the **Download** button on a title, and **Auto-grab** on the titles you follow. Requires Prowlarr in Settings. Off, the page and its sidebar entry are gone, no title offers Download (on its own page, on [Search](Search) or in the Social feed) and Auto-grab is not offered, the Acquisition section and the Auto-grab service row are hidden, and nothing asks Prowlarr or a download client. Downloads already queued are kept and resume when you switch it back on. [Search](Search) and your watchlist are not part of it and keep working. |
| **Local Downloads API** | off | A JSON API for scripts and agents on your network: search, download and follow progress. See [Local API](Local-API). Off, every `/api` path answers 404. Listed while **Downloads** is on, and off whenever that is off. |
| **New releases on Search** | on | Regularly fetches new film releases for the [Search](Search) page's New Releases shelf. Off, nothing is fetched, and the Search page is its search field and your other shelves. |
| **Apps** | off | The [Apps](Apps) launcher for Steam games and other programs outside your library. |

A feature that is part of another is listed only while that one is on, and turning it on from its own page turns the other on too.

A row marked **In development** is a feature that is still being built; it is off by default and switching it on is how you try it.

### Local Downloads API

Appears while the **Local Downloads API** feature is on. See [Local API](Local-API) for how to use it.

| Control | Effect |
|---|---|
| **Generate key** | Creates the key callers send as `Authorization: Bearer <key>`. It is shown once. |
| **Replace key** | Press twice. Creates a new key; the old one stops working. |
| **Address** | The addresses this install answers on, and the path of the API's OpenAPI document. |

### Profiles

Who watches on this install. One card per profile:

- **Picture** — **Add picture** (or **Change picture**) opens the picture field: choose a JPEG, PNG or WebP, drag the square to choose what shows, **Save picture**. **Remove** clears it on the next save.
- **Name** — up to 50 characters; saves when you leave the field or press Enter.
- **Colour** — the circle's colour, from the swatches or the ring.
- **Remove profile** — press, then press again to confirm. The profile's progress, history and remembered settings go with it; the library and the watchlist stay. The last profile can't be removed.

**Add profile** adds another person, up to eight. With more than one profile each browser asks **Who's watching?** the first time it opens the app and remembers the answer, and the active profile's name heads the sidebar's **System** group; press it to switch. Each profile keeps its own progress, resume points, Continue Watching, history and remembered settings; everything else is shared. See [Profiles](Profiles).

### Controls

Remap every keyboard and gamepad binding. Each row shows the action's Key and Pad as keycaps — press a keycap, then the key or gamepad button to put there; the X beside a keycap unbinds it. Choose **Xbox** or **PlayStation** glyph style on the Bindings card. Reset per category on each card, or **Reset all** on the Bindings card, which arms on the first press and resets on the second. New bindings take effect immediately without reload. See [Keyboard & Gamepad](Keyboard-and-Gamepad).

### Players

Shown while the **Remote players** feature is on ([Feature Flags](#feature-flags)). The TVs and other devices on your network that are paired with this install. A device that is not paired reaches nothing but the pairing page; this computer's own browser needs no pairing.

Before a device can reach the install at all, set `bind = "0.0.0.0"` in the [configuration file](Configuration-File) and restart the service. The Pair card says so while the install still listens on `127.0.0.1`.

- **Pair a player** — **Start pairing** shows a six-digit code and the addresses a device can reach this computer at (`http://<address>:<port>`). On an Android TV, install the [TV app](Android-TV-App) first; it asks for the address and then shows the pairing page. There, enter a name for the device and the code, and press **Pair**. The code works for five minutes and closes after five wrong attempts; **Cancel** closes it at once. A paired device's card appears as soon as it pairs.
- **Remove player** — press, then press again to confirm. The device is cut off on its next request and has to pair again.

One card per paired player:

- **What it is** — the device's model, Android version and TV app version, as the app reports them when it connects (from TV app 0.3.0), and the browser engine that shows its pages. A device paired from a plain browser rather than the app shows that browser and its platform instead, such as *Chrome 131 on Android 10*.
- **Connection** — *Connected from* the device's network address while its app holds a connection to this computer, otherwise *Last seen* how long ago and from which address.
- **Paired** — how long ago it paired.
- **Name** — rename the device in place; it saves on Enter or when you leave the field. Status → Playback shows the new name too.

### Library

[![Library settings](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/settings-library.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/settings-library.png)

Five cards; every control saves the moment you change it.

Neither kind of ignore rule will accept a folder you have already imported titles from — it names how many files are involved and asks you to remove those titles from your library first. Adding a rule also clears anything Media Centaur had recorded under it, including files waiting in the [Review Queue](Review-Queue); your files on disk are untouched.

| Card | Control | Notes |
|---|---|---|
| **Data directory** | **Location** (text, commits on Enter or when you leave the field) | Where Media Centaur keeps app-managed files that are not part of your library: artwork for tracked-but-not-owned titles, cached TMDB and app art, and the width derivatives the pages serve. Defaults to the folder the database lives in. Changing it does not move existing files. |
| **Media directories** | **Add** / edit / remove rows; **Scan now** | Directories Media Centaur monitors for video files, each with an optional display name and images directory (artwork cache location), edited in a dialog. Removing a directory takes two presses of its trash button: the first turns it into *Press again to remove*, the second removes it, and anything else you do in between cancels. Scan now forces a full re-scan of every directory — useful after bulk file moves. |
| **Ignore rules** | **By path** — a list: type an absolute path and press **Add**; **Remove** on a row | A path and everything under it, never scanned. Checked as you type: must be absolute, must exist, must sit inside one of your media directories, not already listed. |
| | **By folder name** — same list idiom | A folder name ignored wherever it appears in your media. Matched without regard to case. `Sample` and `Samples` are there by default — an encode sample is padding, and scanning one only produces a Review Queue entry with nothing to match. |
| **Watchlist** | **Take arrived movies off your watchlist** (toggle, default on) | A movie on your [watchlist](Watchlist) leaves it when its file first arrives in the library. A second copy, a bonus feature or a drive coming back online is not an arrival, and a movie you list after it arrived stays listed. If you share your watchlist, the *wants to watch* your friends see is withdrawn with it. Series stay on the list. |
| **Cleanup** | **Keep a missing file's entry for** (stepper, default 30 days) | How long library records for files on disconnected or unmounted drives are kept before cleanup. Explicitly deleted files are removed immediately regardless. Rungs: every day to 14, then 15, 20, 25, 30, 45, 60, 90. |
| | **Recent changes window** (stepper, default 3 days) | How many days back the Status page's recent changes look. Same rungs. |

### TMDB

[![TMDB settings](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/settings-tmdb.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/settings-tmdb.png)

One connection row (see [Connection rows](#connection-rows) under Acquisition for how every row works). Its form has one field:

| Field | Notes |
|---|---|
| **API key** | Get one at [themoviedb.org](https://www.themoviedb.org/settings/api); see [TMDB API Key](TMDB-API-Key). Leave blank on a later save to keep the stored key. |

A passing test is required before TMDB-dependent features appear (Rematch, Review → Search TMDB, Track New Releases).

### Social

Shown while the **Social** feature is on ([Feature Flags](#feature-flags)). Your social profile, identity, relays and sharing choices for the friends network — see [Social](Social) for the whole feature. The friends themselves are managed on **Social → Friends**.

- **Social profile** — the name your friends see you under, up to 50 characters, the colour of your circle, and the picture beside it, in two columns: **Picture** on the left, **Name** and **Colour** on the right, **Save** below them. Before you have an identity the button reads **Create social profile**, and pressing it creates your identity too; until then this is the only card in the section. Afterwards the button reads **Save**, and a saved profile replaces the old one on your relays. A name is required here; a friend who never saves one shows as **Unnamed** to you.
  - **Colour** — the colour of the circle friends see you in. Eight colours to pick from, or drag the slider under them to any other; a new profile starts on one of the eight at random. Friends can choose another colour for you on your card, for themselves only.
  - **Picture** — press **Choose picture** for one JPEG, PNG or WebP file up to 10 MB, then drag the square over it to choose what shows; *How it will look* is your circle with that square. Save cuts it (the middle of the picture if you never touch the square), turns a phone photo the way up you took it, and saves it as 256×256 without the file's metadata (a photo's location, camera and time are not published), and published with your name when you press **Save**. **Cancel** beside the file name drops a file you chose. **Remove**, then **Save**, clears your picture; while a file is chosen, Remove is hidden and the chosen file is what Save publishes. A file of another type shows *Not a JPEG, PNG or WebP*, a larger one *Larger than 10 MB*, and a file that cannot be read as a picture is refused on Save with *That file is not a picture we can read*.
- **Your identity** — the `npub1…` key friends add you by, with **Copy**. It is created when you first press **Create social profile** (or the first time you review a title); opening this section creates nothing. Expand **Secret key** to **Show secret key** and copy the `nsec1…` backup, or paste another one into **Replace with another secret key** and press **Replace identity** twice to move an identity here.
- **Relays** — the servers your activity is published to and read from, each with its live state (**Connecting**, **Connected**, **Synced**, **Not connected**, **Rejected**) and the last error. **Synced** means the relay has answered your feed request, so it serves your key; **Connected** without it means the socket is up but the relay has not yet answered (or closed the feed — the reason is beside the row). The same rows, with how long each relay has been in its state, when it retries, and when it was last heard from, are under **Status → Social**. **Add relay** takes a `wss://` or `ws://` address and who to follow on it — **Only people I add** (the default) or **Everyone on this relay**, for your group's own relay; each row's select changes it later. Switching a relay from Everyone to Only people I add drops the people you followed only through it. **Remove** drops the relay. Each relay is a connection row: its dot is green while connected or synced, grey while connecting, red when not connected or rejected.
- **Sharing** — which of your acts your friends see. Reviewing always shares; these two are off by default.
  - **Share what you watch** (default off) — sends a watched message when you finish a movie or an episode.
  - **Share your watchlist** (default off) — a title you list is shared with your friends; one you drop is withdrawn.

  Each shares from the moment it is switched on; what was sent before stays until you delete it from your own card on **Social → Friends**. See [Social → Sharing what you watch and list](Social#sharing-what-you-watch-and-list).

### Acquisition

Five cards. The first two hold **connection rows**; the other three hold settings that save the moment you change them (there is no Save button outside a row's form).

#### The prowlarr-stack card

Shown at the top of the section while [prowlarr-stack](Prowlarr-Integration#quickest-start-prowlarr-stack) on this computer has connection settings that differ from the ones saved here. It lists each connection that would change with its address, marked **New** or **Changes** (with the fields that change; a credential is never shown), and says whether the stack's completed directory is inside a media directory.

- **Accept and test** saves Prowlarr and both download clients and tests each connection.
- **Decline** saves nothing and hides the card until the stack's settings change.

If the stack's file cannot be used, the card states why and offers no action; see [Troubleshooting](Troubleshooting#the-prowlarr-stack-card-says-its-settings-cannot-be-used).

#### Connection rows

Prowlarr, the torrent client and the usenet client are each one row: a state dot, the name, the address (a link to that service's own web UI), what credential is stored ("API key set", "admin · password set"), the state, and the row's actions. The form only appears when you open it.

| State | Meaning | Actions |
|---|---|---|
| **Not configured** | Nothing stored for this connection. | **Set up** opens the form. |
| **Not tested** | Stored, with no test result: a key set through the environment, or one saved by a version before Save ran the test. | **Test**, **Edit** |
| **Testing…** | A test is running. | **Edit** |
| **Connected · tested N ago** | The last test passed. | **Test**, **Edit** |
| **Unreachable** (Prowlarr, TMDB) · **Unreachable or auth failed** (torrent) · **Unreachable or bad API key** (usenet) | The last test failed. | **Test**, **Edit** |
| **Detected from Prowlarr, not saved** | **Detect from Prowlarr** found this client; nothing is stored yet. | **Review** opens the form pre-filled; **Dismiss** drops the detection. |

**Test** re-runs the connection test on the stored values. A test started from the setup tour counts the same way.

Inside the form: **Cancel** (or Escape) closes it unchanged; **Save** stores the fields, then tests them. The form closes when the test passes; if the test fails it stays open with what you typed, and the values are stored either way. A client slot's form also has **Remove client**, which empties the slot. Opening one row's form closes any other.

**Search**

| Row | Form fields |
|---|---|
| **Prowlarr** | **Address** (e.g. `http://localhost:9696`); **API key** (Prowlarr → Settings → General → Security → API Key). |

The Downloads page's features and Release Tracking's grab buttons stay hidden until Prowlarr's test passes.

**Download clients**

[![Download client settings](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/settings-download-clients.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/settings-download-clients.png)

| Row | Form fields |
|---|---|
| **Torrent client** (qBittorrent) | **Client**; **Address** (e.g. `http://localhost:8080`); **Username**; **Password**. |
| **Usenet client** (SABnzbd) | **Client**; **Address** (e.g. `http://localhost:8085`); **API key** (SABnzbd → Config → General → API Key). |

- **Detect from Prowlarr** (on the card, available once Prowlarr is stored) reads Prowlarr's configured download clients and puts each on its slot's row as *Detected from Prowlarr, not saved*. Prowlarr never returns credentials: press **Review**, enter the password or API key, check the address (Prowlarr often reports a Docker-internal hostname such as `qbittorrent:8080` that only resolves inside the container network), then **Save and test**.
- One client per protocol: Prowlarr routes each grab by the indexer's protocol, and the Downloads page shows both clients' queues merged. Downloads' features appear once Prowlarr plus at least one client have passing tests; the page itself is always in the sidebar.
- The address on the row opens the client's own web UI, where per-job details Media Centaur doesn't mirror live (such as the full log of a failed SABnzbd repair).

**Download button** (its control appears once Prowlarr's test passes; until then the card says so)

What the **Download** button does on a title you don't own yet — on Search, on the Social page's title view and on Downloads. The button performs the chosen mode; its menu carries the other one.

| Setting | Options | Default |
|---|---|---|
| **Default action on a title you don't own yet** | *Manually select release* — the search runs and its plan opens on Downloads, where you swap releases, exclude episodes, and approve. *Auto-select best release* — a clean plan (every episode found at your quality preference) starts downloading without asking; anything that needs a decision parks on Downloads. Also decides whether **Auto-grab** on a watchlist title asks first — see [Watchlist → Tracking](Watchlist#tracking). | Manually select release |

**Auto-acquisition** (its rows appear once Prowlarr's test passes; until then the card says so)

Applied to every release Auto-grab takes — see [Release Tracking → Automatic downloads](Release-Tracking#automatic-downloads).

| Setting | Options | Default |
|---|---|---|
| **Highest resolution** | *4K* or *1080p*. The best release available at the time is taken right away; nothing found at the highest resolution falls back to 1080p. Below 1080p a release is taken only when the title's own lower-quality acceptance is on. Cams, telesyncs, telecines, screeners and workprints are never taken automatically, whatever resolution their title claims. | 4K |
| **Within a resolution** | *Best fidelity* — remux, then WEB-DL, then BluRay encode and DVD rip, then WEBRip/HDTV; expect large files (a 1080p remux commonly runs 25–30 GB). *Save space* — BluRay encodes and DVD rips, then WEB-DL, then WEBRip/HDTV, with remux as the last resort. Nothing is ever excluded by this setting. | Best fidelity |
| **Season packs** | 5–100 % in steps of 5. A season or series pack is taken only when you want at least this share of the episodes it contains; below it, episodes are grabbed one by one and an over-broad pack is offered as a one-click choice on the plan rather than grabbed for you. | 75 % |
| **Search attempts** | 1–50. Failed search cycles before a release is given up on. | 12 |

See [Prowlarr Integration](Prowlarr-Integration) and [Download Clients](Download-Clients).

### Media Import

Three cards; every control saves the moment you change it. Ignored folder names moved to **Library → Ignore rules**, alongside the path-based half.

| Card | Control | Notes |
|---|---|---|
| **Extras folder names** | A list: type a name and press **Add**; **Remove** on a row | Folder names found within your media treated as bonus-feature containers (`Extras`, `Featurettes`, `Special Features`, …). Files inside link to the parent movie as extras. Names you add or remove apply at every stage of the import, not just when a file is first identified. |
| **Remembered matches** | A list, each with **Forget** | Titles you picked by hand in the [Review Queue](Review-Queue#remembered-matches), kept for the name the files were read as. New files read the same way go straight to the library. **Forget** one and its next file is searched on TMDB again. Rematching a title forgets the ones for its files' names. |
| **Matching** | **Auto-approve threshold** (stepper, 0.50–1.00 by 0.05, default 0.85) | A TMDB match scoring at least this confidence goes to the library on its own; lower-scoring matches wait in the [Review Queue](Review-Queue). Lower = more permissive. |
| | **Artwork resolution** (*4K* / *1080p*, default 4K) | The size background artwork (backdrops) is downloaded at: 4K (3840×2160) for the sharpest full-screen art on high-resolution displays, 1080p (1920×1080) for smaller downloads. Applies to newly downloaded artwork; existing artwork keeps its size until refreshed (Maintenance → Re-fetch backdrops). Posters and thumbnails always use a display-appropriate size. |

The **Media import** toggle lives under **Services**, not here.

### Playback

One card, **mpv**; every control saves the moment you change it. The path rows show a green tick when the path resolves and an amber triangle when it does not.

| Control | Notes |
|---|---|
| **mpv binary** (text, commits on Enter or when you leave the field) | Absolute path to your mpv binary (default `/usr/bin/mpv`). |
| **IPC socket directory** (text) | Where mpv's control socket is created for each playback session (default `/tmp`). |
| **Socket timeout** (stepper, default 5000 ms) | How long to wait for mpv to answer on its socket before giving up on a command. Rungs: 100, 250, 500, 1000, 2000, 3000, 5000, 7500, 10000 ms. |

The ffprobe path (default `/usr/bin/ffprobe`, used to detect embedded subtitle tracks) is set in the [Setup Tour](First-Run#setup-tour); if it is missing or wrong, embedded-subtitle detection is skipped silently and only sidecar subtitle files are surfaced.

### Language

The policy that picks audio and subtitle tracks automatically at playback. See **[Playback → Language & subtitle preferences](Playback#language--subtitle-preferences)** for how it behaves and how per-title overrides work.

- **Languages you understand** — a searchable, ordered list of the languages you can follow without subtitles, most-preferred first. Type a name (or code) and pick it to add a chip; reorder with the up/down arrows; remove with ×. This list **saves as you edit** — there's no Save button for it. It drives audio selection and the subtitle-language fallback.
- **Audio preference** — which audio track to prefer: *original language first* (subtitles do the work), *my languages first* (prefer dubs in a language you understand), or *no preference*.
- **Show subtitles** — *only when you don't understand the audio* (the default), *always*, or *never*.
- **Subtitle language** — pick subtitles in *one of your languages*, or *match the audio* (handy for language learning).
- **Subtitle style** — *standard*, or *prefer SDH* (deaf / hard-of-hearing tracks when present).
- **Forced subtitles** — whether to also pull in "forced" subtitles for foreign-dialog scenes when the rest of the audio is understood: *fill gaps* (default), *always*, or *never*.

Each audio/subtitle select saves the moment you change it, as does the language list; there is no Save button. Everything is stored in the database and applies at once — no restart. Individual shows and movies can override this policy; see Playback.

### Maintenance

Recoverable repair actions for the library's metadata and cached artwork — every action here is safe to re-run.

- **Repair missing images** — finds image rows referenced in the database but absent on disk and re-queues each one for download from TMDB.
- **Re-fetch backdrops** — re-downloads every backdrop at the current [Artwork resolution](#media-import) and clears the old cached copies to reclaim disk space. Use it after changing the resolution to bring your existing artwork in line with the new setting (changing the setting also triggers this automatically). Only backdrops are re-fetched — posters and thumbnails are left as they are.
- **Re-derive bonus-feature names** — re-reads each bonus feature's name from its file path, healing names left blank or wrong by an earlier naming bug. A badge shows how many names are currently blank. It re-reads from disk only — no internet access — and is safe to run anytime; it also picks up naming improvements shipped in an update. This same repair runs automatically in the background each time the app starts, so in most cases you never need the button.

- **Refresh image cache** — deletes all cached artwork and re-downloads from TMDB. May take a while on large libraries. The first press turns the button into *Press again to refresh all artwork*; the second press runs it, and anything else you do in between cancels. To refresh just one title instead, use **Refresh artwork** in that title's Manage view; **Refresh from TMDB** beside it asks TMDB about the title's dates and details again (see [Browsing Your Library](Browsing-Your-Library)).

A title's TMDB facts — episode lists, air dates, names, status and the rest — are not repaired here. They follow TMDB on their own: the app checks each title while its release dates are still unsettled and re-applies whatever changed, and **Refresh from TMDB** in a title's Manage view asks right now (see [Browsing Your Library](Browsing-Your-Library)). Cast and crew are fetched once, when a title is imported.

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
