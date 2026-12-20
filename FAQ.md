# FAQ

## What is Media Centaur?

A self-hosted Linux media centre — one application that does library management (scanning your video directories, identifying titles via TMDB, downloading artwork, tracking watch progress) and playback (driving mpv on the local machine via a real-time browser UI). Optionally, it also does acquisition via Prowlarr.

One app. One SQLite database. No transcoding server. No accounts. No cloud.

## Why not just Plex or Jellyfin?

Plex and [Jellyfin](https://jellyfin.org/) are streaming servers — they transcode video on the fly and push it to remote clients (phones, TVs, browsers, Chromecast). Media Centaur doesn't do that. It plays locally, at full fidelity, on the machine it runs on.

If you want to watch your library from a hotel room, use Jellyfin or Plex. If you want a media centre that plays your own library locally at full fidelity — fast at your desk and just as at home on the couch, driving a local mpv window — that's Media Centaur's lane.

## Why no streaming?

**Not a goal.** No web player for remote clients, no Chromecast / AirPlay / DLNA, no access from outside your home network. Media Centaur plays on the machine it runs on, or on an [Android TV or phone](Android-TV-App) paired with it on the same network, which plays the original file as it is. If you want a streaming server, Jellyfin and Plex exist and do it well.

## Why no transcoding?

**Not a goal.** Media Centaur never re-encodes your files. It plays what's on disk, at the resolution and codec the file was authored in. If a file won't play on your hardware, fix the hardware or the file — not the library manager.

Transcoding is CPU/GPU-expensive, produces visibly worse output than the original, and only matters if you're streaming to a weaker device. Since Media Centaur doesn't stream, there's nothing to transcode for.

## Why no Docker?

**Not a goal.** Media Centaur is a native Linux application — install script, systemd user unit, SQLite. If you want containerised, Jellyfin and the \*ARR stack in Docker is a well-trodden path.

For a single-user app that plays local video with mpv and watches a local filesystem, containerisation adds complexity without paying rent.

## Why no multi-user accounts?

**Profiles, not accounts.** Each person who watches on the install picks a profile on the screen and keeps their own progress, history, Continue Watching and resume points — see [Profiles](Profiles). There is no login: no password, no permissions, no share links, nothing one profile hides from another. One library, one watchlist, one social setup and one set of settings serve everyone.

If you need access control for a LAN install, a reverse proxy with HTTP basic auth is as fancy as it gets.

## Why no Windows? What about macOS?

**Windows — not a goal in the near term.** Runs from source on any Unix with Elixir, but the installer and tested path are desktop-Unix. The target user runs a Linux machine — at a desk or under the TV.

**macOS — experimental (Apple Silicon).** The Mac build now ships: the one-line installer works on Apple Silicon, autostart runs via launchd, and in-app updates work the same as on Linux. It's Linux-developer-tested only (we don't own a Mac), so expect rough edges and please report them. Full details, install steps, and the done/not-done list are on the [macOS](macOS) page.

## Why mpv?

Media Centaur hands playback off to [mpv](https://mpv.io/) instead of bundling a player or using an in-browser one. mpv is the right choice because:

- **World-class subtitle rendering.** libass handles every subtitle format correctly — ASS typesetting, SRT, PGS/SUP image subs, external or embedded tracks — and renders them beautifully. No other player comes close.
- **High compatibility.** mpv plays virtually every container and codec you throw at it, at full fidelity, without "this file won't play on your device" problems.
- **Extensible by design.** mpv exposes a Lua scripting surface and a stable JSON IPC socket, both of which Media Centaur uses. The couch overlays, progress tracking, and next-episode logic all hook into mpv rather than replacing it.

Reinventing any of the above is a multi-year project. Delegating to mpv is how Media Centaur stays a library manager instead of a half-baked player.

## How does acquisition work?

It's entirely optional and wraps [Prowlarr](https://prowlarr.com/):

1. You search in Media Centaur (or Release Tracking triggers a search).
2. Media Centaur sends a grab to Prowlarr.
3. Prowlarr routes the grab to *its* configured download client.
4. The download client downloads the file into a media directory.
5. Media Centaur's watcher sees the file, identifies it, and adds it to the library.

See [Prowlarr Integration](Prowlarr-Integration).

## Where did the Upcoming and Downloads pages go?

They merged into one page, **Incoming**, in v0.103.0 — and in v2.4.0 that page split again, by stage. **[Search](Search)** (`/search`) is where you choose what you do not own yet: title search, new releases, your friends' reviews and your watchlist by release stage. **[Downloads](Searching-and-Downloading)** (`/downloads`) is where what you chose is fetched, under three tabs: **Activity** (live downloads and draft plans), **History** (everything that finished) and **Release search** (a direct search of your indexers by release name). `/incoming` is gone and does not redirect; the older `/upcoming` and `/download` addresses stopped redirecting in v1.8.0.

Both pages are always in the sidebar. Search needs a TMDB key; Downloads' features appear once Prowlarr and a download client pass their connection tests, and until then the page says so. See [Release Tracking](Release-Tracking) and [Searching & Downloading](Searching-and-Downloading).

## Why isn't my tracked show on Out Now when episodes have aired?

Because you are caught up to them, as far as Media Centaur knows. Turning tracking on for a series starts your caught-up point at the last episode you finished in Media Centaur, or, if you have watched none of it here, at the latest episode TMDB had aired; episodes up to the point are treated as seen — not counted as out, not searched for by Auto-grab. A show is on Out Now when an episode after the point has aired and your library does not have it. If you have not seen the earlier episodes, press the show's state line on the [Watchlist](Watchlist) page and move the point back to the last one you did see (or to **Nothing yet**) — the episodes after it become out, and Auto-grab wants them; for a series you don't have, the **Download** button on its page gets them too; for a series in your library, the episodes you lack are also gaps in its season list — click one, or **Download more of this show**. See [Where you are in a series](Watchlist#where-you-are-in-a-series).

## Can I link straight to a title?

Yes. Search, Downloads and Social carry the open title in the address as `?title=movie-<id>` or `?title=tv_series-<id>`, with TMDB's id — the film at `themoviedb.org/movie/10331` is `movie-10331`. Such a link opens the title's page on any Media Centaur that has a TMDB API key, whether or not the title is on a list or in that library; from there the bookmark, Download and Review work as usual. Without a TMDB key, only titles already on your lists open, and the page says so.

## Why does a plan's swap picker sometimes start empty?

A TV plan's searches run broadest-first and stop as soon as everything is covered — if a season pack covers the whole season, the individual-episode searches never run, so the picker has nothing deeper to show yet. Click **Find more** in the picker to run that span's own searches on demand. And if you don't want the broad release at all, the **✕** on its row removes it and the planner re-solves with the deeper searches. A movie plan doesn't stop early — all of its searches always run (the film's IMDb id when it has one, the title with its year and without, plus the original-language title when the film is listed under a different one in Latin letters) — so its picker is full as soon as the plan is ready. See [Searching and Downloading → Download plans](Searching-and-Downloading#download-plans).

## Why is the movie it grabbed labelled with a different year than the film?

Release groups tag a film with whichever year their source carried, so the same film circulates as both 2020 and 2021. We search the title with its year and again without it, then take the best release across both. Searching only with the year would hide every copy the groups labelled differently — which is usually where the 4K releases are. The year is only weighed when a release carries no id to identify it by — see below.

## How does Media Centaur know a release really is the title I asked for?

Indexers state which film or show each release belongs to — an IMDb or TVDB id — and where a release carries one that settles it. A release with the right id counts even when its name is mangled or prefixed with a tracker's address, and a release carrying another title's id is turned down however right its name looks.

Releases that carry no id — most of what public torrent indexers return — are matched on the name: the title as TMDB lists it, or the film's original-language title, with accents folded to plain letters and, for a movie, a year either side allowed. A title written in a script with no Latin letters is not searched or matched by name, because releases are not named that way; such a film is found by its id and its Latin title. A TV release also has to name the season and episode you asked for; an id identifies the series, not the episode.

When the match gets one wrong, the gap banner's **Show them anyway** lists every rejected release with the reason, and choosing one assigns it to the plan.

## Will a new movie be grabbed as a cam?

No. A cam, telesync, telecine, screener or workprint is a copy made before the retail release, and the resolution in its name (`CAM-Rip.1080p`) describes the encode, not the picture. Automatic grabs never take one, even for a title set to take lower quality. When such a copy is the only release, the plan board reports the movie as available only in lower quality, with the copy labelled *Cam*, *Telesync* and so on. You can still choose it from there by hand.

## Why isn't a movie that is in theaters grabbed automatically?

Between a film's cinema opening and its home release (digital or disc), the only genuine copies are ones made in a theater. A release posted in that time whose name claims anything else — `1080p WEB`, `BluRay` — is not what it says, and such uploads commonly carry malware beside a short decoy video. Automatic grabs turn down every release posted before the film's home release date as TMDB lists it for the US. When TMDB lists a cinema opening and no home date, the film is treated as in theaters for 180 days from the opening.

The plan board says so: *In theaters since …*, with the home release date when TMDB has one. A film released for the home earlier in another country, or one whose home date TMDB never received, waits for that reason; the gap banner's **Show them anyway** lists the releases that were turned down, and you can choose one by hand.

## Why does the board say a show is only available in lower quality?

Older shows often exist on indexers only as SD or 720p rips — nothing at a 1080p quality preference, and nothing better is coming. The plan board counts those releases per episode and says so, instead of reporting the episodes as unfindable. **Take lower quality for this show** grabs the best of what exists and remembers the acceptance for that title only; your global quality preference is unchanged. It does not start tracking the show — the acceptance is kept against the title itself. Reverse it with **Undo** on the plan board. Once the board is gone, **Reset** clears it: for a title in your library it sits in the Manage sheet behind the gear, above the file list; for one you don't own yet it sits with the tracking controls on the title's page.

## How are anime releases with no season in their name matched?

Fansub groups name a release `[Group] Show Name - 05 [1A2B3C4D]`: an episode number counted through the whole show, and no season. A whole-show pack is named with the title alone, `[Group] Show Name (BD 1080p)`.

Media Centaur reads such a name only for a show TMDB lists with exactly one season (specials aside). There, `- 05` is season 1, episode 5, and a pack named with the title alone is the complete series. A number past the season's last episode (a group numbering the specials 14, 15, 16 after a 13-episode season) is treated as a different episode and not downloaded.

For a show with more than one season the name does not say which season it means, so these releases are left out: the plan board counts them as "didn't match this title". Releases named with a season (`S02E05`, `Season 2`) are matched the same way for every show.

The same rule applies to a file you add yourself: on a one-season show, `[Group] Show Name - 05.mkv` is filed as season 1, episode 5. A number past the season's last episode (`- 14` on a 13-episode show, usually a special) goes to [Episode Mapping](Episode-Mapping) for you to place, and so does any such file on a show with more than one season.

A resolution written as `1920x1080` counts as 1080p, and `3840x2160` as 4K.

## Why didn't my season pack finish the show?

Some shows air in multiple runs (cours) months apart, but TMDB numbers them as one continuous season — while the release world packages each run separately. A "Season 01 COMPLETE" pack is often just the first run, encoded before the later episodes aired, so it physically can't contain them.

Media Centaur checks each release's publish date against every episode's air date and won't credit a pack with episodes that aired after it was released. The later episodes stay wanted instead of being silently marked done. To find them it searches the later run directly — by absolute episode range and by ordinal ("2nd Season"), not the first-run "Season 1" query that only re-surfaces the same pack — and puts any matching pack on the plan as an offer. Later-cour release names are inconsistent, so it never auto-grabs one; you approve it.

In short, a "complete" first-run pack won't make the show look finished while a later cour is still missing — the remaining episodes stay on the plan as offers you confirm.

## Why did a button change its label instead of doing what it says?

Actions with a lasting effect — Dismiss all on Episode mapping, Dismiss on Review (a dismissed file can be restored from the **Dismissed** list), Reset all in Settings › Controls, removing a Watch History row, Cancel download — ask twice in place. The first press arms the button and changes its label to say so; the second press fires. Clicking or moving anywhere else stands it down. There is no separate confirmation dialog.

## Why does Continue Watching still show a movie when its drive is unplugged?

By design. Continue Watching is the list of "things you're in the middle of," not "things you can play right now." If a drive momentarily disconnects or you move a file mid-session, your in-progress titles stay where they are — your progress isn't erased by transient file changes. Plug the drive back in and Play resumes normally.

The Library page works the other way: it only shows titles whose files are currently present, because Library is a catalogue of what's playable.

## Why is Play offering an episode I have already seen?

Play continues from the last episode you played to its end. If you replayed an earlier episode in full, or you are rewatching the series, the next episode after that one is offered, watched or not. Play the episode you want from the episode list; Play continues from there once you finish it.

## I finished a series and started it again. Why does it say I'm partway through?

Starting a finished series again counts from its first episode. Once you finish an episode again, Play offers the one after it, the progress bars show how far you are this time, and the series is on Continue Watching until you finish its last episode. The watched marks from the first time stay.

## Why didn't Play go back to the episode I skipped?

Play only moves forward from the last episode you finished. A skipped episode stays unmarked in the episode list, and you can play it from there; the series is finished when you finish its last episode.

## I started something and stopped straight away. Why is there no resume point?

A position under 60 seconds does not count. Play still starts from the beginning, no progress bar is drawn, and the title is not added to Continue Watching.

## Why does a watched episode show time remaining?

You are at least a minute into playing it again. The watched mark is kept and its check stays on the row, beside the time remaining. The replay position goes away when you finish the episode or finish a later one; to drop it by hand, press **Mark unwatched** and then **Mark watched**.

## I have two files for the same episode or movie. Which one plays?

The one with the highest resolution. Between two files of the same resolution it is the larger one, and between two of the same size, the one that was imported first. The title's page shows the same file that plays.

Deleting one of the two files from the title's page removes that file only. The episode or movie stays in your library with the other file, and your watch progress is kept.

## I added a subtitle file next to a video. When does it show up?

Within a few seconds, with nothing to click. A subtitle file counts for a video when it sits in the same folder and starts with the video's file name: `Sample.Movie.2020.mkv` is matched by `Sample.Movie.2020.srt` and by `Sample.Movie.2020.en.srt`. The part between the name and the extension is read as the language. Recognised extensions are `.srt`, `.vtt`, `.ass`, `.ssa` and `.sub`.

The title's subtitle languages update, and a [paired TV](Playback#on-a-paired-tv) or phone gets the file the next time you press play. Deleting or renaming the file is followed the same way. Files added while Media Centaur was not running, or while their drive was unplugged, are picked up by the scan that runs at startup and when the drive comes back.

This also covers subtitles a download stack fetches after a release has finished: they arrive after the import, and are picked up when they land.

## Who can see my activity?

Anyone who can read the relays you publish to. A review — and, if you turn those on, a watched or listing message — is a signed message pushed to the relays configured under **Settings → Social**; whoever can read a relay can read what you put on it. On a relay with a pubkey allowlist that is your group and nobody else. On a public relay it is everyone. Nothing leaves your machine until you add a relay, and nothing is sent to any server we operate — there isn't one. What any [profile](Profiles) on the install finishes goes out under the install's one identity; friends see one person. See [Social](Social).

## Does Media Centaur modify my files?

**No.** It only reads them. No renaming, no moving, no re-encoding. Metadata lives in Media Centaur's own SQLite database; artwork lives in a `.media-centaur/images/` directory next to your video files. Your video files themselves are untouched.

## Does Media Centaur's database grow forever?

**No.** Every kind of operational data has a declared retention policy — background jobs, diagnostic logs, download/tracking activity, cached search results, and so on age out automatically on a daily sweep. The one deliberate exception is your **watch history**, which is kept forever (it's yours; remove individual entries from the History page). Each subsystem's drill-in on the Status page has a **Data retention** section showing exactly what's kept, for how long, and what the last sweep removed — see [Troubleshooting → Data retention](Troubleshooting#data-retention--whats-kept-whats-pruned).

## What about backups?

See [Backup & Restore](Backup-and-Restore). Short version: back up the SQLite database, the TOML config file (`~/.config/media-centaur/media-centaur.toml`), and the `.media-centaur/images/` directories, and you can restore to a new machine.

## How do I update?

```sh
~/.local/lib/media-centaur/current/bin/media-centaur-install --update
```

There is no auto-update — you control when updates happen. See [Installation → Update](Installation#update).

## How do I uninstall?

```sh
~/.local/lib/media-centaur/current/bin/media-centaur-install --uninstall
```

Config and data are preserved unless you explicitly delete `~/.config/media-centaur/` and `~/.local/share/media-centaur/`.

## What gets sent to GitHub when I click "Report errors"?

The environment block (app version, Erlang/Elixir, OS, locale, uptime), the error fingerprint, occurrence counts, and up to 5 recent log lines from the same error bucket. All of this is shown in a preview panel before you confirm, so you can read every character that would be sent and cancel if anything looks personal.

Automatically scrubbed before display: file paths, UUIDs, API keys, IP addresses, emails, configured external URLs. Not automatically scrubbed: file titles if they appear inside a free-form error message.

Nothing is sent unless you click **Confirm & open GitHub**. The submission is your own browser opening a pre-filled GitHub issue form. There is no server-side telemetry.
