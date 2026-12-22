# Troubleshooting

**Status** is your first stop. Open a subsystem there — file watching, media import, downloads, metadata — and its **Technical logs** section shows the latest lines from that part of the app. **Open in console** takes you to the full log for that subsystem. **Status → System** also carries the service's systemd journal, which survives restarts and is where to look after a crash. It reads only while you have the section open. If the lines stop arriving — the service restarting under an open panel will do that — **Reconnect** starts the reader again without closing the page.

The console (`/console`) holds the full log stream with filtering by component, level and text. Opened from a subsystem's **Open in console**, it shows only that subsystem's lines; what you change there lasts for that visit only, and **Show all logs** returns to your own console filter. To open the full console directly, type the address. The text you search for stays in the box after a reload, and **copy** and **download** hand over exactly the lines the search shows.

The console and the systemd journal read oldest at the top, with new lines arriving at the bottom. They follow new lines as they arrive. Scroll up and they stay where you are while new lines keep arriving below; a button counts them, and pressing it — or pressing End, or scrolling back to the bottom — follows again. Nothing is lost while you read.

## Reset by re-running the installer

The installer is idempotent and is the most reliable fix for anything that touches the install itself — a stuck in-app update, a half-applied release, a missing or corrupted file under `~/.local/lib/media-centaur/`, or "the version number isn't what I expect." Your config (`~/.config/media-centaur/`), data (`~/.local/share/media-centaur/`), and cache (`~/.cache/media-centaur/`) live elsewhere and are preserved across reinstalls.

```sh
curl -fsSL https://raw.githubusercontent.com/media-centaur/media-centaur/main/installer/install.sh | sh
```

If you'd rather not pipe `curl` to a shell, the bundled installer that ships in every release does the same job:

```sh
# Update to the latest tag using the installer already on disk.
~/.local/lib/media-centaur/current/bin/media-centaur-install --update

# Force a reinstall of the current latest tag (useful after a half-applied update).
~/.local/lib/media-centaur/current/bin/media-centaur-install --update --force
```

If the service is stuck rather than the install, a restart often clears it without touching anything on disk:

```sh
systemctl --user restart media-centaur.service
```

The atomic install layout keeps the previous release's tree at `~/.local/lib/media-centaur/releases/<old>/`, so a manual rollback is always available if a new release misbehaves.

## The service won't start

Check status and logs:

```sh
systemctl --user status media-centaur.service
journalctl --user -u media-centaur.service -n 100 --no-pager
```

Common causes:

- **`Port already in use`** — another service is on the configured port (default 2160). Stop it, or change `port` in `~/.config/media-centaur/media-centaur.toml` and restart.
- **`No such file or directory: ~/.config/media-centaur/media-centaur.toml`** — config wasn't seeded. Copy the default: `cp ~/.local/lib/media-centaur/current/share/defaults/media-centaur.toml ~/.config/media-centaur/media-centaur.toml`.
- **`environment variable SECRET_KEY_BASE is missing`** — the app reads it from `~/.config/media-centaur/secrets.env`. If that file is gone, run the installer again, which creates it. Versions before 1.60.1 also show this error when started by hand with `bin/media_centaur start`, because only the service loaded the file.
- **`could not lookup Ecto repo MediaCentaur.Repo because it was not started`** — v2.16.0 read a setting before its database was open and exited at every start. Re-run the installer (above); v2.16.1 fixes it.

## New files aren't being detected

- Confirm the directory is listed in **Settings → Library → Media Directories**.
- Confirm the **File watching** toggle is on in **Settings → Services**.
- Confirm the file is actually *inside* a media directory (not a symlink into one — inotify doesn't follow symlinks reliably).
- Check that no **Ignore rule** covers it: **Settings → Library → Ignore rules**, either a path it sits under or a folder name anywhere above it.
- Check the **Status** page (`/status`) and click the **File watching** tile. For each folder it shows what the watcher is actually doing (**v0.86.0 and later**):
  - **Last scan** — when it last looked and what it found, e.g. *"Last scan 2m ago · 1,432 files · 3 new"*. If this timestamp never advances, the watcher is stuck, not idle.
  - **Files settling** — a freshly added file is held briefly while it finishes copying before it's imported, shown as e.g. *"2 files settling"*. If you just dropped a file, this is the expected, healthy in-between state — give it a few seconds.
  - **A reason when a folder is unavailable** — instead of a bare *"unavailable"*, you'll see why: *"drive not mounted — waiting for it to come back"* (re-attach the drive) or *"inotify-tools not installed — live detection off"* (install it, below).
- Press **Scan now** in **Settings → Library** to force a full re-scan of every media directory.
- Open **Status → File watching**, expand **Technical logs**, and watch for events as you drop a file in.

Linux kernel limits can bite large libraries. If inotify reports "watch limit reached", raise it:

```sh
sudo sysctl fs.inotify.max_user_watches=524288
```

Persist it by adding `fs.inotify.max_user_watches = 524288` to `/etc/sysctl.conf`.

### Files were detected but never showed up in the library *or* the Review Queue

If a file was added while the TMDB metadata service was briefly unreachable, older versions could detect the file but then quietly drop it — so it landed in neither your library nor the Review Queue. A related bug could record a single TV season twice, which blocked every episode of that show from importing.

Both are fixed in **v0.72.9 and later**. After updating, press **Scan now** in **Settings → Library** — any previously stranded files are re-checked and imported automatically. Nothing on disk is lost; this only re-runs detection for files that were never linked.

### My media directories are set, but nothing is imported

Files are identified with TMDB before they join the library, so importing waits until a TMDB key is stored and its connection test has passed. Until then Home and Library read *Connect TMDB to import your media*, and the **Media import** tile on Status reads *Not configured*.

1. Open **Settings → TMDB**.
2. If the row reads *Not configured*, press **Set up**, paste your key and press **Save**.
3. If it reads *Not tested* (a key set through the environment, or saved by a version before v2.23.0), press **Test**.
4. If it reads *Unreachable*, press **Edit**, correct the key and press **Save**.

When the row reads *Connected*, the files found so far are imported with no scan or restart. The same happens after a TMDB outage: files found while TMDB was not answering are imported when it answers again.

In **v2.22.0 and earlier**, files found before a working key existed failed one by one and stayed out of the library until a restart or a key save in Settings. A key entered in the setup tour did not retry them.

### I confirmed a file in the Review Queue and it never showed up in the library

In **v1.46.0 and earlier**, a confirmed file left the queue before it was added to the library. If adding it then failed, the file was in neither place, and it came back to the queue after the next restart without the match you chose. The usual cause is a TV match for a file whose name has no season and episode number.

From **v1.47.0** the file stays in the queue, marked **Importing**, until it is in the library, and comes back marked **Not added** with the reason if it can't be added — see [Review Queue → After confirming](Review-Queue#after-confirming). From **v1.48.0** a file with no season and episode number goes to [Episode mapping](Episode-Mapping) once you confirm its series, and you choose its episode there.

### A file I confirmed as a series is in Episode mapping, not the library

Its name doesn't say which episode it is — no episode number, or a season the show doesn't have — so it waits in [Episode mapping](Episode-Mapping) for you to place it. Open **Review → Episode mapping**, check the recommended episode, and **Confirm matches**.

### Files I don't want keep showing up in the Review Queue

Screen recordings, game captures and downloaded clips sitting in a media directory are video files, so Media Centaur tries to identify them and files what it can't match into the [Review Queue](Review-Queue). Add an **Ignore rule** for them in **Settings → Library → Ignore rules** — by path if they live in one folder, by folder name if that folder appears in several places.

Adding the rule also clears what was already recorded for those files, including their Review Queue entries. Your files on disk are untouched.

In **v1.30.0 and earlier** the rule only stopped *future* scans: anything already recorded under the ignored folder stayed in the Review Queue and was re-checked against TMDB on every restart. If you added a rule on an older version, the leftovers clear themselves the first time you start an updated build.

### I moved my media to a new drive and the library looks empty

Move your files, then point Media Centaur at the new location in **Settings → Library → Media Directories** (edit the existing entry, or remove the old path and add the new one). On the scan that follows, Media Centaur recognises files that simply *moved* — same path within the media directory, same size — and re-links them to their existing library entries, so your watch history and metadata are preserved. You can also press **Scan now** in **Settings → Library** to trigger it immediately.

You should **not** need **Clear database** for a move. (Re-linking moved files is available in **v0.77.1 and later**.)

Caveats: a file you *renamed* or re-encoded no longer matches and is imported as a new entry; a single file moved into a running media directory is picked up on the next scan.

## TMDB isn't matching / metadata is wrong

- Confirm the API key in **Settings → TMDB**: the row reads *Connected* after a passing test, and **Test** runs it again.
- Filter the Console to `:tmdb` and look for rate-limit or auth errors.
- Files with generic names (`video.mkv`) won't match — rename them to something like `Sample Movie (1999).mkv`, or add them to the [Review Queue](Review-Queue) and pick manually.
- Low-confidence matches wait in the [Review Queue](Review-Queue) — they don't go to the library until you confirm.
- **Metadata and artwork stop updating** — when TMDB stops answering, rejects your API key, or rate-limits us, the app stops asking: the scheduled checks of tracked titles are held and artwork is served from what has already been downloaded. It re-checks every five minutes, and the held checks run within a quarter of an hour of TMDB answering again. Your library and its existing artwork are unaffected; only new metadata waits.
- Search results are cached for as long as TMDB marks them fresh, about an hour, so a title added to TMDB in the last hour can be missing from a repeated search until that hour passes. Title details are kept for good and asked about again only when a check is due, or when you press **Refresh from TMDB** on the title (see [Release Tracking](Release-Tracking)). The **Connections** tile on the Status page shows how many TMDB answers came from the cache.

## A title is missing its poster or has the wrong artwork

- Open the title, switch to its **Manage** view, and click **Refresh artwork** to re-fetch its poster, backdrop, and logo from TMDB. New artwork appears in place as the download finishes — no page reload needed.
- If the button does nothing useful, the title may not be matched to TMDB yet: use **Rematch** first (it needs a working TMDB connection — check **Settings → TMDB**).
- To rebuild artwork across the whole library at once, use **Settings → Maintenance → Refresh image cache**.
- A neutral block with the title's name in place of every poster and backdrop from one media directory, and no Play button on them, means the drive holding that directory is offline — a USB or network drive that is unplugged, or one that had not finished mounting when the app started. The Library page says which directory, and the **Storage** tile on the Status page shows it too. Nothing to do: within a couple of seconds of the drive mounting the artwork and the Play button return on their own, on every open page, without a reload.

## Playback: mpv won't open

- Confirm mpv is installed: `mpv --version`.
- Check the path in **Settings → Playback → mpv path** — it should be the absolute path printed by `which mpv` (usually `/usr/bin/mpv`).
- Check socket permissions: `ls -la /tmp/media-centaur-*.sock` — the user running the service must be able to write `/tmp`.
- Filter the Console to `:playback` and play the problem file; the launch errors surface there.

### "mpv exited before playback started" — no window appeared

This usually means Media Centaur was started **before** your desktop session was ready, so the service has no `WAYLAND_DISPLAY` / `DISPLAY` environment variable to hand to mpv. mpv has nowhere to draw, exits with status 1, and (because it runs without a terminal) leaves no error message of its own.

Media Centaur now tries to recover automatically by scanning `$XDG_RUNTIME_DIR` for a Wayland socket and `/tmp/.X11-unix` for an X11 socket. If neither is reachable it refuses to launch and the UI surfaces "Media Centaur can't reach your desktop. Restart it after signing in." instead of the silent failure.

If you still see the failure on a machine where a desktop session is clearly running:

1. From a desktop terminal, push your session env into systemd-user and restart:
   ```
   systemctl --user import-environment WAYLAND_DISPLAY DISPLAY XDG_SESSION_TYPE
   systemctl --user restart media-centaur
   ```
2. Verify the running service sees them — read its environment directly:
   ```
   tr '\0' '\n' < /proc/$(systemctl --user show -p MainPID --value media-centaur)/environ | grep -E '^(WAYLAND_DISPLAY|DISPLAY|XDG_RUNTIME_DIR|XDG_SESSION_TYPE)='
   ```
   If `WAYLAND_DISPLAY` and `DISPLAY` are absent from the output, repeat step 1.

## Playback: progress isn't saving

- Progress only saves during *continuous* watching. Jumps larger than 3 seconds reset the "actively watching" timer; you need 10 continuous seconds before saves begin.
- Quitting with `q` skips the save (that's the point of `q` vs `Q`). Use `Q` or `Esc` to quit-and-save.
- Completion happens at the closing credits (see [Playback](Playback)); the watched mark then stays until you mark the item unwatched.
- Stopping within the first minute changes nothing you can see: Play, the progress bars and Continue Watching ignore a position under 60 seconds.

### A film that was playing during *Update now* is not tracked afterwards

Only on the update to the release that introduced [profiles](Profiles). Media Centaur records a playing film under the profile that started it, and it learns that profile back from the running mpv when it restarts. An mpv started by the release before profiles carries no profile, so after the update Media Centaur leaves it alone rather than guess: the film keeps playing, but its position is not saved and nothing is recorded in Watch History when it ends. Close mpv and press **Play** again; the title resumes from the last position saved before the update.

Automatic updates wait for playback to end, so this only happens with a manual **Update now** while something is playing.

### Progress from the seconds around an update may be lost

During an update the database is migrated a few seconds before the new version starts serving. In that window the version going out cannot save position, so a film playing through a manual **Update now** loses at most the last few seconds of position; everything saved before the update is kept.

## Playback on a TV

### A subtitle track is listed as "Not on this TV"

The TV app's player outputs video straight to the panel for native resolution and HDR, so it draws no subtitles itself; the page over the video draws text subtitles (SRT, ASS) from the track's text. Image subtitles — PGS/SUP from Blu-ray, VobSub from DVD — are pictures, not text, and cannot be shown on the TV. The track is listed disabled, and a file whose only subtitles are images says so in the menu. Play it on this computer, where mpv renders every format, or add a text track beside it.

### No surround sound from the TV app

The TV app decodes audio to PCM and hands it to the TV, which plays it through its speakers or passes PCM on to whatever is connected. Bitstream passthrough of DTS or Dolby to a receiver is not offered.

### Status shows "two connections are open as this player"

The full warning reads "its channel was replaced moments after it connected — two connections are open as this player and cut each other off". Two copies of the app are connected to the install as the same device, and each cuts the other off as it reconnects, so play, seek, Back and subtitles work only about half the time. Close the app on that device (swipe it away from the recent apps) and open it again. App version 0.4.3 and later cannot get into this state by themselves; update an older app.

### The log shows lines starting "player … app (…)"

These are the app's own log lines, sent to the install by app version 0.4.3 and later, with the time on the device's clock. A line written while the device could not reach the install arrives when it next connects.

## Acquisition (Prowlarr / Download client) not working

- **No download features on the Downloads page** (no release search, no plans, no grab buttons — the page only shows a notice to connect Prowlarr) — Prowlarr or the download client isn't configured *and tested green*. Fill in **Settings → Acquisition** and press **Test connection** for each. Saving any field clears the prior test result, so re-test after every change.
- **Test connection fails** — confirm the URL is reachable from the Media Centaur host (`curl -sf <url>`), and the API key / credentials are correct.
- **SABnzbd says the key is rejected but the key is right** — SABnzbd with hostname verification on (`inet_exposure = 4` in `sabnzbd.ini`) answers a request from a host it does not whitelist with the same *API Key Incorrect* it gives a bad key. Add the Media Centaur host name to SABnzbd's `host_whitelist`. The app reports both cases as rejected credentials, not as an unreachable client.
- **Status says "Download client unreachable"** — open the issue: it lists each download client with its address, how long it has been offline and what went wrong. *Connection refused — nothing is listening at this address* means the client isn't running, or listens on a different port than the one in Settings. *HTTP 404 — something else answers at this address* means another program holds the client's port. Find it with `ss -ltnp | grep :<port>`, then free the port or move the client to another one. A client started in Docker fails to start at all when its port is taken, so check the container too. The issue clears within a few minutes of the client answering again.
- **A download reads "Waiting — Prowlarr could not reach your download client"** — Prowlarr found the release but could not hand it to SABnzbd or qBittorrent. The download is held: nothing is searched or grabbed until Prowlarr can reach the client again, which the app checks once a minute; nothing counts against its attempts, and picking a different release will not help. A download that reads "Waiting — Prowlarr is unreachable" is held the same way until Prowlarr answers. Check that the client is running, then that Prowlarr's own download-client entry points at it (Prowlarr → **Settings → Download Clients → Test**). Prowlarr's **System → Logs** names the host and port it tried. While this keeps happening, the Status page's Downloads tile carries the warning **Prowlarr could not hand releases to the download client**, and the Heads-up glyph beside the Downloads page's tabs names it too, alongside a download client the app itself can't reach or that rejected its credentials; both clear within a minute of the link recovering.
- **Nothing is searched or downloaded while Prowlarr is down** — deliberate. When Prowlarr stops answering, rejects the API key, or answers with every indexer backed off, the app stops asking: downloads wait, plans stay on *Searching*, and tracked titles are not re-planned. It re-checks once a minute, and everything it held resumes within a minute of Prowlarr answering again — no attempt is spent and nothing is lost. While it lasts, the Status page's Downloads tile carries **Search provider unreachable**, **Search provider rejected the API key**, or **No indexer available**; the warning stays up for as long as the outage does, and clears within a minute of recovery.
- **A download's card says "Only a pack has this episode"** — a week of searching found no single release of the episode, but a season pack or a complete-series release contains it. Picking the pack downloads all of it; **Cancel download** if the episode is not worth that. The list on the card only ever holds releases that contain the episode, so an empty list with **Search Prowlarr again** means the indexers have nothing for it right now.
- **A download reads "Grabbed — Waiting for your download client to pick it up"** — normal, and usually over in seconds. Prowlarr reports whether it managed to hand the release to your client, not whether the download started, so this is the gap between the two. Nothing to do; the download moves on by itself.
- **A download reads "Not at your client"** — the grab was accepted and half an hour later the release still hasn't appeared in your download client's queue, so it never will. Use **Pick a different release**. If every grab ends up here, the fault is the hand-off itself: check Prowlarr → **Settings → Download Clients → Test**, and the client's own logs for rejected additions (a full disk or an unwritable category path will make a client silently drop what it is handed).
- **Grab succeeds and the download is visibly in the client but nothing is moving** — the download will read *Downloading* or *Stalled*. Check the client's own queue and logs; a stalled torrent with no seeders is abandoned automatically after six hours.
- **Download completes but doesn't appear in library** — the download client's save directory isn't inside a media directory. Fix the client's completion path.
- **A download is stuck on "Downloaded — Finished at your download client. Importing, or already in your library."** — the job finished but no new file reached your library, so the download can't complete. Most often it's a duplicate: a different release of something you already have, so there was nothing new to import. Use **Pick a different release**, or **Cancel download** to clear it. (Manual grabs that *do* land clear from In flight automatically.)
- **A search finds 0 releases for a title that should have plenty** — read the exact wording of the verdict at the top of the plan board; it distinguishes the cases. **"Couldn't check availability"** means the search asked nobody: after a few failed queries Prowlarr temporarily disables an indexer (a "back-off"), and a warning glyph beside the Downloads page's tabs names the affected indexer and when it retries (hover it for the details). Wait for the retry, or fix the underlying failure (in Prowlarr's **System → Indexer health**; a VPN the indexer traffic routes through having dropped is a common cause) and press **Search again**. While every indexer is backed off the app stops searching on its own — the banner reads **Couldn't check availability — no indexers are answering** — and starts again within a minute of one coming back. **"N results came back, but none looked like this movie"** means releases exist but failed the title match — **Show them anyway** lists them with the rejection reasons, and choosing one overrides the match. **"No indexer had anything"** with a recent check means the emptiness is real.

See **[Prowlarr Integration](Prowlarr-Integration)** and **[Download Clients](Download-Clients)**.

### The prowlarr-stack card says its settings cannot be used

Nothing was changed in any of these cases.

- **"a format this version of Media Centaur does not read"**: the stack is newer than Media Centaur. Update Media Centaur (**Settings → System → Update now**) and open the page again.
- **"cannot be read"** or **"can be changed by other users of this computer"**: run `./setup` in the stack's directory. It rewrites the file with the right contents and permissions.
- **"a download client Media Centaur has no driver for"**: the stack names a client other than qBittorrent or SABnzbd. Set the connections up by hand under **Settings → Acquisition**.

### I installed prowlarr-stack and no card appears

- The card appears only when the stack's settings differ from the saved ones. If the connections are already saved and match, there is nothing to offer.
- You pressed **Decline** before. The card returns when the stack's settings change; until then, set a connection with **Set up** or **Edit** on its row.
- The stack predates the wiring file. Run `~/prowlarr-stack/update`.
- The stack and Media Centaur run under different users or on different computers. The file is readable only by the user who installed the stack; set the connections up by hand.

### Status says "Finished downloads directory is missing"

Media Centaur is using prowlarr-stack's connection settings, and the directory the stack puts finished downloads in does not exist. Usually its drive is not mounted. Mount it; the report clears within five minutes.

### Status says "Finished downloads land outside the media directories"

The stack's completed directory is not inside any media directory, so Media Centaur never sees the finished files and each download stays at "Verifying". Add the directory, or a directory that contains it, under **Settings → Library**.

### A VPN-tunneled qBittorrent shows as unreachable

When qBittorrent runs through the stack's VPN tunnel and the tunnel drops, the stack stops qBittorrent until the tunnel is healthy again, and Media Centaur reports "Download client unreachable" for that time. Downloads resume on their own when the tunnel returns. `journalctl --user -u prowlarr-stack-tunnel-watch` shows each stop and start; `docker logs gluetun` shows why the tunnel dropped.

## Release Tracking isn't showing anything

- Release Tracking only tracks *follow-ups* to titles already in your library. If you haven't added anything yet, it's empty by design.
- Open the title and press **Refresh from TMDB** to ask right now, or filter the Console to `:tmdb` and wait for the next check — the day after the title's next known date, or weekly when none is known. A restart runs a check pass at boot.

## Social and relays

Activity only moves when a relay is connected and both people have added each other's key. See [Social](Social) for the setup.

- **A relay row shows "Rejected"** — the relay refused your key, either at sign-in or by closing your feed with *restricted: this key is not a member of this relay*. That is an allowlist relay doing its job: send its operator your npub (**Settings → Social → Your identity → Copy**) and ask to be added. Nothing re-authenticates automatically once they do — remove the relay and add it again (or restart Media Centaur) to pick up the new access.
- **A relay row stays "Not connected"** — read the reason beside the row: *connection refused* (nothing is listening at that address or port), *host not found* (the name does not resolve), *timed out* (the host does not answer), *TLS failed* (the certificate is not trusted, or the relay is plain `ws://`), *closed by relay*, or *unresponsive* (the socket stopped answering pings and was dropped). The row under **Status → Social** also shows how long it has been down and when the next attempt is. Check the address: it must start with `wss://` or `ws://` (adding one that doesn't raises *Relay addresses start with wss:// or ws://* and saves nothing). Confirm the host is reachable from the Media Centaur machine, and that a firewall or VPN isn't blocking the outbound WebSocket. Reconnects back off from 1 second to a minute, so give a restarted relay up to a minute — this is also the status shown while backing off between attempts.
- **A relay row stays "Connecting"** — the server accepted the TCP connection but never completed the WebSocket upgrade. Check the address and port again, and look at the relay's own logs; this is not the backoff state (that shows as **Not connected**).
- **A relay row shows "Connected" but never "Synced"** — the socket is up but the relay has not answered your feed request. The reason beside the row is the relay's own: an overloaded or read-only relay, or one that closed the subscription. Nothing arrives from that relay until it reads **Synced**.
- **A friend's reviews never appear** — all four have to be true: you added their npub under **Social → Friends**, they added yours, you are both on at least one relay in common, and that relay shows **Connected** on both sides. Activity from keys you haven't added is discarded on arrival, so a typo in the npub looks exactly like silence. Check the **Feed** tab — a friend's reviews and listings land there, not on the watchlist.
- **A relay row shows "blocked: kind 12160 is not stored by this relay"** — the relay predates social-relay v0.7.0 and does not store profiles, so friends on it do not see your name. Everything else still works. Ask its operator to upgrade ([Hosting a Private Relay → Backup and upgrades](Hosting-a-Private-Relay#backup-and-upgrades)); Media Centaur sends your profile again on every connect, so it lands once the relay is upgraded.
- **A friend shows as "Unnamed"** — they have not saved a name under **Settings → Social → Social profile**, or their profile has not reached a relay you share (see the row above). Give them your own name for them from their card under **Social → Friends** in the meantime.
- **A friend's picture does not show** — they have not published one, you switched off **Show their picture** on their card under **Social → Friends**, or the picture file is missing on this install; it comes back when their next profile arrives.
- **You sent a review and nothing happened** — with no relay connected the review is stored and published when one connects, so the Review dialog's relay line is the thing to read before sending. Your own reviews show on your card under **Social → Friends** whether or not a relay took them.
- **The Social tile turns amber or red** — *A relay is unreachable* (amber) means one relay has been down for more than three minutes and the others still carry your activity; *No relay reachable* (red) means all of them are; *Relay rejected this identity* (red) means a relay refused your key. The tile clears on its own when the condition does. Drill into the tile for the per-relay rows.

## The UI feels stale

- A LiveView reconnect usually fixes it — reload the page.
- If reloads don't help, open `/console` and flip on the `phoenix` and `live_view` filter chips (hidden by default) — any realtime connection errors will show up there. These are framework logs, so they appear only on `/console`, not on Status.

## The Updates tile on the Status page is amber or red

The **Updates** tile reports the health of Media Centaur's self-update. It stays calm when everything's fine — *an available update is not a problem*, just information you'll see when you drill in. It only changes colour when updating itself is in trouble:

- **Amber — checks failing.** Media Centaur has tried and failed to reach GitHub for new releases several times in a row. Usually a temporary network or GitHub outage; it clears itself once a check succeeds. If it persists, check your connection and whether GitHub is reachable.
- **Amber — checks stalled.** Automatic checks are on, but none has succeeded in a long time (well past your configured interval) — the scheduler looks stuck. Try **Check for updates** in Settings → System; if that also fails, restart the service.
- **Red — update failed.** An update tried to download and install but couldn't (a failed download, a checksum mismatch, or an install error). Your current version keeps running. Open **Settings → System** and try **Update now** again; if it keeps failing, [reset by re-running the installer](#reset-by-re-running-the-installer).

Drill into the tile for the live details — current version, when it last checked and when the next check is due, whether automatic install is on, and a progress bar while an update is applying. When an update is available, the tile previews **what's new** in that release; below it, your update **history** lists recent versions — expand any one to read the improvements it brought.

## What the subsystem tiles show

Most tiles stay calm and only colour when something needs attention — but you can drill into any of them for a live readout of what that part of Media Centaur is doing.

A tile reads one of three ways. **Green** means the subsystem is set up and nothing has gone wrong. **Amber or red** means something has. **Grey — "Not configured"** means the subsystem can't do anything yet because a prerequisite is missing: File watching needs a media directory, Media import needs a media directory and a TMDB key with a passing test, Metadata needs a TMDB key, Downloads needs Prowlarr or a download client, Social needs a relay. Drill in and the tile names the one setting that starts it. On a fresh install most tiles are grey, which is the honest reading — green would say everything is fine when in fact nothing is running yet.

Per-tile detail:

- **Playback** — what's playing now with progress, or, when idle, what you've recently watched plus lifetime totals (hours watched, titles completed, day streak).
- **Downloads** — whether your download client and Prowlarr indexers are reachable, plus throughput totals (acquired, success rate, and how many are active — which links through to the Downloads page). It names what is wrong when something is: the search provider unreachable or rejecting its API key, no indexer answering, or Prowlarr unable to hand releases to your client. Those warnings last as long as the problem does and clear within a minute of it being fixed.
- **Connections** — one chart per server Media Centaur talks to (TMDB, the TMDB image CDN, Prowlarr, your download clients, GitHub). Pick a window — 5 minutes to a month — and every chart follows it. Each bar is one slice of that window: grey is what went out, red is what failed, and the faint segment on top is what the local cache answered instead (a cached answer never went out, so it is not a request). The blue line is the mean response time, read on the right-hand scale. Hover any chart to read the same moment on all of them; move away and the figures beside each chart return to the window's totals — requests, failed, cached, mean response time, and when the server last answered. The TMDB chart also shows how many of its rate-limit slots are free. A line reading **Down since HH:MM** marks a server the app has stopped asking — Prowlarr or TMDB, held until a probe says it can answer again. Expand **Recent requests** for the last 20 calls with their status and timing. The tile turns amber when TMDB has been unreachable, rate-limiting, or rejecting your API key for a few minutes, or when most recent requests to the TMDB image CDN are failing; Prowlarr, download-client, and GitHub trouble is reported by their own tiles instead.
- **Updates** — see above: current version, check schedule, what's new in an available update, and an expandable per-version history.
- **Social** — one row per relay (state, how long, the reason, when it retries, when it was last heard from), your friend count, and how many activities you've sent and received.
- **System** — runtime health: uptime, memory and process counts, your database size, and host details (OS, Erlang/Elixir versions).

## Data retention — what's kept, what's pruned

Media Centaur cleans up after itself, and tells you exactly how (**v0.89.0 and later**). Drill into any subsystem tile on the Status page and its **Data retention** section lists the retention policies that apply to that subsystem — what data is kept and for how long — together with live pruning stats: when the last sweep ran, how much it removed, and the all-time total.

The one store that does not live in the database is the **Connections** charts' request history. It is kept in memory and written once a minute to `traffic.snapshot` beside the database file, so the database never takes another writer for it. A crash loses at most the last minute of counts; after an update that changes the file's layout the history starts over. Nothing else depends on it, and deleting the file while the app is stopped simply empties the charts. Its size shows on the **System** tile as **Request history**.

The built-in policies:

- **Background jobs** — finished jobs (completed, cancelled, or discarded) are deleted after 7 days, continuously.
- **Diagnostic events** — the log events behind incidents are deleted after 30 days. **Resolved incidents** are deleted 90 days after resolution; open and acknowledged incidents are kept until you deal with them.
- **Download activity logs** — the per-step activity events behind downloads are deleted after 90 days. The download records themselves are kept.
- **Search corpus** — cached indexer search results are deleted after 30 days, continuously.
- **Image download queue** — bookkeeping for finished artwork downloads clears after 7 days; entries nothing has touched for 30 days are dropped. The artwork files themselves are never deleted by this — only removing the title removes its images.
- **Update staging files** — leftovers from interrupted update attempts are removed after 2 days.
- **Database snapshots** — the copy of the database taken before an update changes it; the newest 3 are kept. See [Backup & Restore](Backup-and-Restore#snapshots-taken-before-an-update).
- **TMDB titles and artwork** — the app's stored copy of a title's TMDB details, and its cached artwork, are removed 7 days after they were last fetched or used, once nothing refers to the title: not in your library, not on your list, not tracked, not being downloaded, not in a friend's activity.
- **Library change log** — only the 100 most recent changes are kept.
- **Absent files** — files missing for 30 days (with their drive confirmed present) are unlinked from the library; see [Adding Your Library](Adding-Your-Library).
- **Watch history** — kept **forever** by design; remove individual entries from the History page if you want them gone.

The sweep runs once a day in the early morning (UTC). You don't need to do anything — the panel exists so you can see it working.

## Still stuck?

[Open an issue](https://github.com/media-centaur/media-centaur/issues/new) with:

- What you expected.
- What actually happened.
- The recent log lines from the affected subsystem on **Status**, or a download from `/console`.
- `journalctl --user -u media-centaur.service -n 200 --no-pager` output (scrub for anything sensitive before sharing).

Reports help the project.

## Reporting a problem to the developer

The **Status** page (⚙ Status in the nav) is your health dashboard: one tile per subsystem (File watching, Media import, Metadata, Playback, Updates, …), calm when everything's fine and coloured only when something needs attention. When Media Centaur detects a problem you haven't looked at yet, a small blue count appears on the **Status** item in the sidebar — visit the Status page and it clears. While any tile shows an error, the Status icon also carries a small red dot; it stays until the underlying issue is resolved or dismissed, so a glance at the sidebar tells you whether something is broken right now.

The board keeps itself tidy so it reflects what's happening **now**, not a growing pile of history:

- **Issues from an older version clear themselves after you update.** Once you're running a newer release, the exact code that produced an earlier issue is gone, so Media Centaur resolves those reports automatically (they're closed, not erased — still there if you go looking).
- **Normal, transient events aren't flagged at all.** Closing a browser tab mid-load, a dropped connection, or your computer waking from sleep are everyday occurrences, not faults — they won't raise a report. Likewise, a brief flurry of background work (say a batch of artwork downloading at once) is handled smoothly rather than surfacing a cluster of errors.

So if a report you saw earlier has vanished after an update, that's expected — it means the cause shipped out with the old version.

There are two ways to start a report, both composed entirely in-app. The finished report is posted as a **public GitHub issue under your own GitHub account**, so you'll need a (free) GitHub login to post it:

- **A problem Media Centaur already spotted.** Click a coloured subsystem tile to drill in, then click the **issue** to open its detail view — when and how often it happened, plus its evidence: the recent log lines, or for a condition a health check raised (such as *No relay reachable*), what the check saw, one line per relay, client or service with its state and how long it has been that way — so you can understand it before deciding. From there, **Report this** files a report anchored to that incident and its captured context.
- **Something's wrong that the system *didn't* flag.** Click **Report a problem** at the top of the Status page. Media Centaur attaches a snapshot of the current system state so the developer still gets useful context, even though nothing was auto-detected.

Either way you get a short guided flow:

1. **Describe what's happening** in your own words (optional for an already-detected issue, the main thing for a generic report).
2. **Review and edit the exact text that will be posted.** It's automatically scrubbed of file paths, UUIDs, API keys, IP addresses, emails, and any URLs you've configured (Prowlarr, download clients) — but **please read it**, since private file titles or usernames inside a message aren't auto-removed. Edit or delete anything you'd rather not share; what you see is exactly what's posted.
3. **Review and post.** Media Centaur copies the report to your clipboard and opens a prefilled **new GitHub issue** — paste it in and submit. The issue is **public** (that's how the problem gets tracked and fixed), so give the text one last glance before posting. No GitHub account? Use the **Copy** button and share the text however you like.

## A release finished downloading but its download is stuck on "Downloaded"

This applies to grabs started from a **manual / free-text search** (not a TMDB
match). Media Centaur records the torrent's **infohash at grab time** and uses
that — not the release name — to recognise the file once it lands in your
library. Earlier versions matched by name only, so a release whose on-disk name
differed from the search-result title (an added `LIMITED` / `PROPER` / `REPACK`
token, a tracker prefix, and so on) could import successfully while its download
stayed on "Downloaded". As of the current release this is
fixed for new grabs. A download left stuck from before can simply be
cancelled — the downloaded file is already safely in your library.

## A download landed in Review instead of my library

Media Centaur checks that a finished download is actually the title it was
asked for. When a release names a different film or show — by IMDb/TMDB id, or
by a release year that cannot be the tracked title's — the file waits in
**Review** rather than being filed under the wrong entry.

Two different works can share a title exactly. Before this check, a search for
a tracked film could match a same-named film from another year, download it,
and file it — leaving the tracked title still missing and the same release
grabbed again on the next search.

Open **Review**, confirm what the file actually is, and match it by hand. If it
is genuinely the title you wanted, matching it there files it normally.

## A torrent was cancelled moments after it started

Soon after a torrent that Media Centaur chose starts, it reads the torrent's file list from qBittorrent. A torrent that contains no video file (an archive-only upload, which Media Centaur cannot unpack) or that contains an executable (a program, installer, script or shortcut: `.exe`, `.scr`, `.bat`, `.cmd`, `.msi`, `.com`, `.lnk`, `.apk`, `.vbs`, `.js`, `.ps1`, `.pif`, `.hta`) is treated as a dead release: the download is cancelled with its files as soon as the list is read, and the next release is tried. The download's timeline states which of the two it was. A torrent whose file list qBittorrent does not have yet is checked later, and each torrent is checked once. Usenet downloads are not checked this way, and torrents you added to qBittorrent yourself are never touched.

## A tracked title downloads the same release over and over

Fixed as of v1.22.1. A release already downloaded for a title you are still
waiting on is not downloaded again — previously only a *failed* download was
remembered, so one that finished without delivering the title could be picked
again on every search.

If you have duplicate copies from before the fix, delete the extras from the
title's entry; the first copy is the one to keep.

## A season pack completed but the show is still missing later episodes

Shows that air in multiple runs (cours) are numbered as one season by TMDB, but
a "Season 01 COMPLETE" pack is usually only the first run — it was encoded
before the later episodes aired. Media Centaur won't mark those episodes covered
by a pack that predates them, so they stay wanted rather than being silently
dropped. Open the plan: the missing episodes carry an offer for any later-run
pack the search found (named by episode range or "2nd Season") that you can
approve. If no later-run release exists yet, they keep being searched as they
become available. See
[FAQ → Why didn't my season pack finish the show?](FAQ#why-didnt-my-season-pack-finish-the-show).

## SABnzbd says "Repair failed, not enough blocks"

The articles that make up the download are missing or damaged on your usenet
provider, and the release didn't include enough par2 repair blocks to
reconstruct them. This is a property of that particular upload — retrying it
fails the same way.

Media Centaur handles it without you: the failed job is cancelled and the
download moves on to a different release. The exact SABnzbd message
appears on the download while the failed job is in the queue, and stays in
its History afterwards ("Release abandoned — download failed" with the
message underneath). The download's window and **Settings → Acquisition** both
carry an **Open SABnzbd** link if you want the full job log.

If *every* release of an older title fails this way, your provider's retention
is likely too short for it — a provider or indexer with deeper retention is the
fix, not more retries.
