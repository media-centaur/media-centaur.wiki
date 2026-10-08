# Watch History

The Watch History page (`/history`) is a chronological record of everything the active [profile](Profiles) has watched in Media Centaur — every play, pause, completion, and resume. Another profile's watching is on its own page, after a switch; the Playback figures on the Status page count every profile together. Open it via the **Watch history** link on the Status page's Playback drill-in, or navigate directly to `/history`. (It has no sidebar entry of its own — it's a record you consult occasionally, not a daily destination.)

[![Watch history — stats and heatmap](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/history-heatmap.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/history-heatmap.png)

## What you'll see

- **Stats bar** — totals for the selected period: hours watched, items finished, sessions started.
- **Heatmap** — a GitHub-style calendar showing your daily viewing density at a glance. Hover (or focus with the keyboard) any cell to see that day's totals.
- **Filter pills** — narrow the list by event type (started / completed / etc.) or by date.
- **Search** — free-text filter across titles in the visible window.
- **Event list** — every event in reverse-chronological order. Each row links back to the entry it concerns and includes a per-event remove button when focused.

Before your first finished watch none of the above appears — a stats bar of zeroes, a blank heatmap and filters for nothing say less than the message explaining what the page collects. They arrive with your first watch. Filtering everything out is different: the filters stay, since they're what you adjust to get rows back, alongside a single **Clear filters**.
- **Re-watch badge** — a small `Nx` badge (e.g. `3×`) appears next to titles you've completed two or more times. The count is the total across history, so you can spot the things you keep coming back to.

## Keyboard and gamepad navigation

Every control on the page — filter pills, search input, date badge, event list, pagination — responds to arrow keys and the gamepad d-pad. The per-event remove button reveals itself when its row takes focus, so you can prune a mis-recorded watch without reaching for a mouse.

## Pruning history

To remove a single event (e.g. a bumped Play that you didn't actually watch), focus its row and press Enter / A on the remove button. The first press arms it — the label changes to confirm — and the second press removes the row. Moving away stands it down. There is no undo once it goes; watching the title again records a new event.

When there is no history yet the page says so and offers **Browse the library**.

There is currently no bulk-delete; the page is meant for review and ad-hoc cleanup, not mass editing.

## What feeds the history

Watch History is populated by mpv playback sessions. A session writes events at start, on pause/resume, every 60 seconds during continuous playback, and at end-of-file or quit-with-save. See [Playback](Playback) for the underlying lifecycle.

## Related

- **[Playback](Playback)** — what generates each event.
- **[Browsing Your Library](Browsing-Your-Library)** — the Continue Watching zone is the live counterpart to Watch History.
- **[Profiles](Profiles)** — whose history this is, and how to switch.
