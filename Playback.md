# Playback

Media Centaur plays videos locally on the machine it's running on, using [mpv](https://mpv.io/) as the player. The browser UI is the remote control — you don't watch videos in the browser.

## Why mpv

mpv renders every subtitle format correctly (ASS typesetting, SRT, PGS/SUP image subs, external or embedded), plays virtually every container and codec at full fidelity, and exposes a scripting surface Media Centaur uses to track progress and drive overlays. Delegating to mpv is how Media Centaur stays a library manager instead of a half-baked player. [Full rationale →](FAQ#why-mpv)

## Starting playback

From any entry — movie, episode, collection, TV series — press **Play** (Enter on keyboard, A on gamepad, click with mouse). Playback starts right where you are: no detail page opens first. With a mouse you can also hover any card on the Home or Library page and click the play button that appears. An mpv window opens fullscreen on the local display.

Media Centaur figures out *what* to play for you:

| You press Play on | What plays |
|---|---|
| A movie | The movie from the start, or from where you stopped if you were at least a minute in |
| A TV series you haven't started | The first episode |
| A TV series you're partway through | The episode after the last one you finished, or the episode you stopped partway through if you stopped it more recently |
| A TV series whose last episode you finished | The first episode; the button reads **Watch again** |
| An individual episode | That episode, from where you stopped if you were at least a minute in |
| A movie collection | Chosen the same way as a series' episode, over the collection's films in release order |

## What Play continues from

For a TV series or a movie collection, Media Centaur records the last episode or film you played to its end, for each [profile](Profiles). **Play** continues from the one after it.

| Situation | What happens |
|---|---|
| Rewatching | Start a series again and finish an episode, and Play offers the next one, even though every episode is already marked watched. The series is back on Continue Watching until you finish its last episode. |
| Replaying an earlier episode | Play an earlier episode to its end and Play continues from there. To return to where you were, play the episode you want from the episode list; Play follows it. |
| Skipping an episode | Play does not go back for it. The series is finished when you finish its last episode; the skipped episode stays unmarked in the list. |
| Stopping partway | An episode you stopped at least a minute into is offered first, at that point, when you stopped it after the last episode you finished. An older one starts at that point when Play reaches it. |
| Stopping within the first minute | Nothing changes: not what Play offers, not the progress bars, not Continue Watching. |
| Marking watched or unwatched by hand | The place Play continues from does not move. In a series where you have played no episode to its end, Play starts at the first episode not marked watched. |
| Deleting episodes you finished | The place is kept. |

The button says what it will do:

| The button reads | When |
|---|---|
| **Play** | You haven't started the title |
| **Play S2E4** (**Play Episode 4** in season 1) | The next episode starts from its beginning |
| **Resume S2E4** | The next episode continues from where you stopped |
| **Watch again** | You finished the last episode, or the movie |

In a collection the button names the film.

### Progress bars

The bar on a Library card, on a Continue Watching card and along the artwork on a title's page show the same measure: how far you are through the episodes in your library, counting the part of the next episode you have watched. On a rewatch, with episode 1 of 3 finished, it reads 33% whatever is marked watched. Only episodes in your library are counted, so if you delete episodes as you finish them the bar stays near the start.

A season's header on the series page counts watched marks instead, so on a rewatch a season can read fully watched while the bar shows how far you are this time.

## Language & subtitle preferences

Media Centaur also figures out *which tracks* to play. A per-install **policy** (Settings → Playback → **Language & Subtitles**) decides the audio language and whether subtitles appear — for example "original audio when available, English subtitles only when the audio isn't a language I understand." The matching tracks are selected automatically when mpv launches, so you don't re-pick them every time.

**Per-title overrides.** When a show or movie needs different tracks than your default, just change the audio or subtitle track in mpv (press `TAB`) during playback. If your choice differs from what the policy picked, Media Centaur remembers it for that specific show or movie, for the [profile](Profiles) that was watching, and applies it on that profile's next play — the next episode, or a rewatch. Overrides are stored as *languages*, not track numbers, so they survive a re-download that reorders the tracks in the file. A subtitle track with no language tag can be remembered too: the next play selects the file's untagged subtitle track, and the detail view shows it as *Untagged subtitles*.

The picture is remembered the same way on a [paired TV](#on-a-paired-tv): choose **Fill width** under **Picture** in the player's menu for a show whose video has black bars in the picture itself, and every episode opens filling the screen's width from then on. **Fit**, the whole picture with nothing cut off, is the default.

Audio, subtitles and the picture are remembered separately: changing the subtitles leaves a remembered audio language as it is. Each column of the player's menu starts with **Default**, marked while that setting follows your policy (or Fit) and showing what it plays; choosing it forgets that one setting for the show and switches back to the default.

Remembered settings show up in the show or movie's detail view: open **Manage** (the cog) and look for the **Remembered settings** line (for example *"Japanese audio · English subtitles · Fill width"*). Press **Reset to default** there to forget them and go back to your policy and Fit.

## Resume

Progress belongs to the [profile](Profiles) that pressed **Play**: resume points, completion and the Continue Watching row are that profile's, and another profile starts the same title from its own position. It is saved as you watch:

- Every 10 seconds during continuous playback.
- On pause, stop, or end-of-file.
- Not during seeks — jumps larger than 3 seconds reset the "actively watching" timer.

An item is marked **complete** when you reach its closing credits. If the file has a chapter marking them, that chapter is used. Otherwise the credits are assumed to take the last 10% of the file, but no more than 8 minutes for a movie or 3 minutes for an episode, so a long film is not marked finished before its last scene. Finishing marks the item watched, and the mark stays until you mark it unwatched; playing the item again does not clear it. Each finish adds an entry to [Watch History](Watch-History), so an item finished twice is listed twice.

A watched item you are playing again keeps its check and also shows the time remaining; its control reads **Mark unwatched**, as for any watched item.

## Next episode

When a TV episode ends, the next one starts in the same player window — no relaunch, no black screen. While the credits roll (for files with a credits chapter), a **Next Episode** button appears in the bottom-right; press **Enter** or click it to jump ahead. If you do nothing, the credits play out and the next episode follows. Nothing is ever skipped for you.

In the last 20 seconds of an episode the button becomes a countdown — **"Next episode in Ns"** — whether or not the file has chapters, so auto-play never starts unannounced. Press **Enter** to play the next episode right away, or simply exit the player as usual if you're done watching. Pausing pauses the countdown.

The chain stops on its own at the end of a season or series, and when the next episode isn't downloaded — playback never jumps over a missing episode. Turn auto-advance off in **Settings → Preferences → Auto-play next episode**; finishing an episode still moves **Play** on the series card to the next one.

## Offline storage

If a media directory is on a removable or network drive that's currently unavailable, the **Play** button is replaced with a muted **Offline** indicator on every card and detail panel for files in that directory. The indicator clears automatically as soon as the drive comes back; you don't need to refresh.

This avoids the older silent-failure mode where pressing Play on an unmounted file did nothing.

## When playback fails

If mpv refuses to open a file (bad codec, stale mount, unreadable file), Media Centaur surfaces the actual error in a flash message — for example *"Failed to recognize file format."* or *"Error opening input file"* — instead of silently doing nothing. When the error looks like a missing file, the message includes a hint to check that the underlying drive is mounted.

mpv's full diagnostic output is also captured to **Status → Playback** (and to `/console` under the `playback` component) and to the systemd journal, so you can investigate after the fact without re-running.

## Multiple concurrent playback

Media Centaur can track multiple mpv processes at once — useful if you want to preview something on a second screen while the main TV is playing something else. Each session is tracked independently and its progress is saved separately, under the profile that started it; switching profiles in the browser does not move a running session to the new profile.

## Built into the player

Media Centaur adds these to mpv on every play. Nothing to install.

| Feature | What you get |
|---|---|
| Track menu | `TAB` opens Audio, Subtitles and a **Sound** column (night mode, dialogue boost). Sound choices are remembered per folder. `n` toggles night mode without opening the menu. |
| Skip Intro | A button on intro chapters. **Enter** or a click jumps to the next chapter. |
| Next Episode | A button while the credits roll when the next episode is queued, and a countdown in the last 20 seconds. See [Next episode](#next-episode). |

They run only when Media Centaur starts mpv. Your own `~/.config/mpv/` (settings, key bindings, scripts) applies as usual; Media Centaur never writes there. To turn a feature off, create `~/.config/mpv/script-opts/media_centaur.conf`:

```ini
skip_intro=no
next_episode=no
track_menu=no
```

If you copied `skip-intro.lua`, `next-episode.lua` or `track-menu.lua` into `~/.config/mpv/scripts/` from an earlier version, delete them, or each button appears twice. **Status → Playback** names them while they are present.

## Controls

While mpv is running, you drive playback from the keyboard / remote / gamepad directly. See **[Keyboard & Gamepad](Keyboard-and-Gamepad)** for the full list.

The highlights:

| Key | Action |
|---|---|
| `SPACE` | Play / pause |
| `LEFT` / `RIGHT` | Seek −5s / +5s |
| `DOWN` / `UP` | Seek −30s / +30s |
| `TAB` | Audio / subtitle track menu |
| `n` | Night mode |
| `f` | Toggle fullscreen |
| `ESC` / `q` / `Q` | Quit. Position is saved either way. |

## On a paired TV

A TV paired under **Settings → Players** ([how to pair](Settings-Reference#players)) runs the Media Centaur TV app instead of a browser: the app shows the same pages, driven by the TV's remote, and plays files with its own built-in player at the panel's native resolution and HDR. Pressing **Play** on the TV starts the title on that TV; pressing it in a browser on this computer starts mpv here, as always. Resume, the next episode, progress and the finish prompt work the same on both, recorded under the [profile](Profiles) picked on the TV.

**Status → Playback** lists every player: this computer first, then each paired TV or phone with whether it is connected. Under each player is what it is playing, for which profile, and how far in. If a TV's connection drops during a film, its row says *waiting for the player* while this computer waits up to a minute for the TV to reconnect. If it reconnects, the viewing carries on; if not, the viewing ends with its progress saved.

While a file plays on the TV, the page stays over the video and is the player's display. Any key shows the title and a seek bar with chapter marks, which fade after four seconds. The **Skip Intro** and **Next Episode** buttons and the countdown appear as on the desktop, and **OK** on the remote presses them. **Menu** opens **Audio, subtitles & picture**: the audio and subtitle tracks, and the picture's **Fit** or **Fill width** (for a video with black bars in the picture itself). Each column starts with **Default**; a choice is remembered for the show, each setting on its own. Text subtitles (SRT, ASS) show on the TV, subtitle files beside the video included; image subtitles (PGS, DVD) cannot be drawn by the TV's player and are listed as *Not on this TV*. Skipping forward past the end of a file plays out its last second and ends it as usual. If the computer running Media Centaur restarts during playback (an update, say) or the network drops for a moment, the TV holds the picture and carries on from the same spot once the host is back, for outages up to a few minutes. Continue Watching on the TV floats what the TV is watching, and this computer's floats what it plays here. The desktop's Sound column (night mode, dialogue boost) is not on the TV yet. The remote's keys: [Keyboard & Gamepad → On a paired TV](Keyboard-and-Gamepad#on-a-paired-tv-during-playback).

## After mpv closes

When mpv exits (end of the queue or manual quit), Media Centaur saves the final position and returns you to the browser. The series card's **Play** continues after the last episode you finished, or resumes the one you stopped in, so quitting mid-credits or mid-episode loses nothing.

If you finished a movie (you reached its end credits) before closing mpv, the movie's page opens with a row above its buttons: **Review** to share what you thought with friends, **Delete this file** to clear it off disk (press twice to confirm), and **Done** to dismiss the row. For a movie in a collection, the collection opens on that movie, and Delete removes only that movie's files.

The same happens when you finish a show — when the episode you finished is the latest one TMDB lists as aired, not just the last one you have downloaded. If the show has ended, the row offers **Review**, **Delete all files** and **Done**. If it's still airing, the row says you're caught up and offers **Review**, **Track release dates** (so the next episode shows on your watchlist) and **Done**; nothing is offered for deletion. Finishing an earlier episode shows nothing.

The row opens for the [profile](Profiles) that was watching. If the browser has switched to another profile by the time mpv closes, nothing opens.

Turn it off under Settings → Preferences → **Ask after finishing a title**.

## Recovery

If you restart Media Centaur while mpv is still playing, Media Centaur reconnects to the running mpv process on startup and resumes observing, under the profile that started it — no interruption, no lost progress. The one exception is the update that introduced profiles: see [Troubleshooting](Troubleshooting#a-film-that-was-playing-during-update-now-is-not-tracked-afterwards).
