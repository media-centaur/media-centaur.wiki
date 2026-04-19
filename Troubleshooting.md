# Troubleshooting

The Console drawer (press `` ` `` backtick from any page) is your first stop — every subsystem's logs flow into it, tagged by component, filterable live.

## The service won't start

Check status and logs:

```sh
systemctl --user status media-centarr.service
journalctl --user -u media-centarr.service -n 100 --no-pager
```

Common causes:

- **`Port already in use`** — another service is on the configured port (default 2160). Stop it, or change `port` in `~/.config/media-centarr/media-centarr.toml` and restart.
- **`No such file or directory: ~/.config/media-centarr/media-centarr.toml`** — config wasn't seeded. Copy the default: `cp ~/.local/lib/media-centarr/current/share/defaults/media-centarr.toml ~/.config/media-centarr/media-centarr.toml`.
- **`SECRET_KEY_BASE not set`** — regenerate it: `mix phx.gen.secret` → paste into `~/.config/media-centarr/secrets.env`.

## The Watcher isn't detecting my files

- Confirm the directory is listed in **Settings → Library → Watch Directories**.
- Confirm the Watcher toggle is **on** in **Settings → Watcher**.
- Confirm the file is actually *inside* a watch directory (not a symlink into one — inotify doesn't follow symlinks reliably).
- Check **Settings → Watcher → Statistics** — it shows files seen and last-scan time.
- Press **Scan now** in the Watcher settings to force a full re-scan.
- Open the Console (`` ` ``), filter to `:watcher`, and watch for events as you drop a file in.

Linux kernel limits can bite large libraries. If inotify reports "watch limit reached", raise it:

```sh
sudo sysctl fs.inotify.max_user_watches=524288
```

Persist it by adding `fs.inotify.max_user_watches = 524288` to `/etc/sysctl.conf`.

## TMDB isn't matching / metadata is wrong

- Confirm the API key in **Settings → TMDB**; the **Test connection** button is honest.
- Filter the Console to `:tmdb` and look for rate-limit or auth errors.
- Files with generic names (`video.mkv`) won't match — rename them to something like `The Matrix (1999).mkv`, or add them to the [Review Queue](Review-Queue) and pick manually.
- Low-confidence matches wait in the [Review Queue](Review-Queue) — they don't go to the library until you confirm.

## Playback: mpv won't open

- Confirm mpv is installed: `mpv --version`.
- Check the path in **Settings → Playback → mpv path** — it should be the absolute path printed by `which mpv` (usually `/usr/bin/mpv`).
- Check socket permissions: `ls -la /tmp/media-centarr-*.sock` — the user running the service must be able to write `/tmp`.
- Filter the Console to `:playback` and play the problem file; the launch errors surface there.

## Playback: progress isn't saving

- Progress only saves during *continuous* watching. Jumps larger than 3 seconds reset the "actively watching" timer; you need 20 continuous seconds before saves begin.
- Quitting with `q` skips the save (that's the point of `q` vs `Q`). Use `Q` or `Esc` to quit-and-save.
- Completion is locked at 90% of duration; once complete, it never regresses.

## Search / Prowlarr not working

- **No Search link in the nav** — Prowlarr isn't configured. Fill in **Settings → Prowlarr** and use **Test connection**.
- **Search returns no results** — check Prowlarr's **Indexers** page. If Prowlarr returns results there but not via Media Centarr, it's an API-key or URL issue.
- **Grab succeeds but download never starts** — Prowlarr → download client hop is broken. Check Prowlarr's **System → Logs**.
- **Download completes but doesn't appear in library** — download client's save directory isn't inside a watch directory. Fix the client's completion path.

See **[Prowlarr Integration](Prowlarr-Integration)**.

## Release Tracking isn't showing anything

- Release Tracking only tracks *follow-ups* to titles already in your library. If you haven't added anything yet, it's empty by design.
- Check **Settings → Release Tracking → Region**. A European release-date window won't show US-only titles as "available."
- Filter the Console to `:release_tracking` and wait for the daily check to fire (or force a refresh in the Releases page).

## The UI feels stale

- A LiveView reconnect usually fixes it — reload the page.
- If reloads don't help, open the Console (`` ` ``) and flip on the `:phoenix` and `:live_view` filter chips (hidden by default) — any realtime connection errors will show up there.

## Still stuck?

[Open an issue](https://github.com/media-centarr/media-centarr/issues/new) with:

- What you expected.
- What actually happened.
- The last ~50 Console entries (Console drawer → menu → export).
- `journalctl --user -u media-centarr.service -n 200 --no-pager` output (scrub for anything sensitive before sharing).

Reports help the project.
