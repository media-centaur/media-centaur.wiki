# Keyboard & Gamepad

Media Centaur works the same at the desk and on the couch — every screen can be fully driven from a keyboard or a gamepad, and both are supported simultaneously (pick up whichever is closer).

[![Keyboard focus ring](https://raw.githubusercontent.com/media-centaur/media-centaur/main/docs-site/assets/screenshots/keyboard-focus.png)](https://cdn.jsdelivr.net/gh/media-centaur/media-centaur-assets@main/screenshots/keyboard-focus.png)

## Customizing bindings

Every keyboard key and gamepad button listed below can be customized at **Settings → Controls**. The Controls page doubles as a cheat sheet — every binding is visible there regardless of whether you're editing.

To rebind:

1. Open Settings → Controls
2. Press the keycap you want to change — the Key or the Pad one
3. Press the new key (or gamepad button) you want to bind
4. If the key was already used, the two bindings swap automatically

Press Escape while a keycap says *press…* to cancel. The X beside a keycap unbinds it, leaving the slot empty.

With a keyboard or gamepad: Down walks the rows, Right steps into a row's keycaps, Select on a keycap starts listening, and Select on the row itself rebinds its key.

On a paired TV the Controls page shows the Key slot alone: the TV app is driven by the remote and has no gamepad support, so gamepad buttons are bound from the computer.

Gamepad glyphs (A/B/X/Y vs ✕/○/□/△) are display-only — toggle between Xbox and PlayStation style at the top of the Controls page.

## Universal remotes count as keyboards

Most universal remotes can send keyboard events to the PC, either natively over Bluetooth (e.g. a Harmony paired as a Bluetooth keyboard) or via a receiver like [Flirc USB](https://flirc.tv/), which translates IR button presses into standard keystrokes. Anything that arrives as a keyboard event — from a $15 Flirc dongle to a $200 Harmony setup — drives Media Centaur exactly the same way as a keyboard plugged into the USB port.

In practice, this means you can sit on the couch with whatever remote you already own, program your preferred buttons to the keys below (arrow keys, Enter, Esc, Backspace, `p`, `[`, `]`), and never touch the machine running Media Centaur.

## In the browser UI

All bindings shown here are **defaults**. Every one of them can be remapped at **Settings → Controls** — see the section above.

### Navigation

| Keyboard | Gamepad | Action |
|---|---|---|
| Arrow keys | D-pad / Left stick | Move focus |
| `Enter` | A (button 0) | Select — confirm or activate the focused item |
| `Esc` | B (button 1) | Back — close the open dialog, or jump to the main menu; press it in the menu to return to where you were |
| `Backspace` | Y (button 3) | Clear — clear the page's search or filter: Library's filter, the search box on Search, Downloads (then its History search) and the Watchlist |
| `Tab` / `Shift+Tab` | — | Walk focus through the page (web default) |

### Tabs

On a page with tabs — Downloads, Review and Episode mapping, Social — these switch to the previous or next tab from anywhere on the page, without walking up to the tab row. They do nothing while a dialog is open.

| Keyboard | Gamepad | Action |
|---|---|---|
| `[` | LB / L1 (button 4) | Previous tab |
| `]` | RB / R1 (button 5) | Next tab |

### In a text field

Arrow keys still move between fields while one is focused. Typing, `Enter` or `Backspace` starts editing; while editing every key types. `Enter` or `Esc` stops editing and keeps the text; a second `Esc` clears it, and `Esc` on an empty field goes back as usual.

### The button legend

With a gamepad, a legend at the bottom of the screen shows what each button does where the cursor is: **B** reads Menu, Back, Close or Exit; **Y** Clear appears where a search or filter can be cleared; **Start** Play on a playable card; **LB/RB** Tabs on a page with tabs. PlayStation controllers show their own symbols.

### Playback

| Keyboard | Gamepad | Action |
|---|---|---|
| `p` | Start / Menu (button 9) | Play the focused card |

`Enter` / A on a card opens its detail view; `p` / Start on a card (the Library grid, Home's shelves, Search) starts playback directly. Inside a detail view, press `Enter` / A on Play.

### During playback on a TV

These act while a file plays on a [paired TV](Playback#on-a-paired-tv), where the page over the video is the player's display. The defaults are the keys a TV remote sends; if your remote has no Menu key, open Settings → Controls on the TV and bind **Audio, subtitles & picture** to a key it does have. No gamepad buttons are bound by default.

| Keyboard | Gamepad | Action |
|---|---|---|
| `Play/Pause` | — | Pause or resume the playing video. Outside playback, the same key is Play |
| `Fast forward` | — | Skip 30 seconds ahead |
| `Rewind` | — | Skip 30 seconds back |
| `Menu` | — | Audio, subtitles & picture — open the track menu; press again to close it |

A key the TV's own system takes before the app — Sony's Info key during playback, for one — cannot be bound.

The focus context is aware of which page you're on — the input system's nav graph routes the key/button to the right behaviour for that screen.

### Library toolbar

**Enter** / A on **Sort** opens its menu with the cursor in it, on the current order; **Up** past the top or `Esc` / B closes it and returns to Sort.

### In the Review Queue

**Up**/**Down** walk the list — the header, each divider and each file. **Enter** / A ticks the row under the cursor; on a divider it ticks every file under it. Once something is ticked, **Down** past the last row or **Right** from any row reaches the action bar: its search results first, the search box and buttons above them. **Enter** / A on a result matches every ticked file to it. `Esc` / B in the bar returns to the list — from the search box too, keeping the search — and **Left** from the results does the same; from the list `Esc` / B goes to the main menu. **Up** from the top of the list reaches **Waiting** / **Importing** / **Dismissed** and the filter.

### In a title's detail view

A detail view has two parts: the row of buttons (Play, Cast, Manage) and the body below it — seasons and episodes for a series, extras for anything. The Cast button swaps the body for the cast grid. A movie collection adds a poster strip between the two: **Down** from the buttons lands on the poster of the film currently showing, **Left**/**Right** move along the strip, and **A**/**Enter** switches the page to that film. For a title you don't own, **Download** stands where Play does; its chevron and a series' scope select open a short list under the row with the cursor in it — **Up** past its top or **Esc**/B closes it — and the body is the release dates card once the title is on your list.

| Keyboard | Gamepad | Where | Action |
|---|---|---|---|
| Left / Right | D-pad | Button row | Move between Play, Cast and Manage |
| Down | D-pad | Button row | Enter the body — the list on the episode Play would play, the cast grid on its first card |
| Up / Down | D-pad | List | Move through seasons and episodes |
| Right | D-pad | List | Open the season under the cursor, or reach an episode's own controls |
| Left | D-pad | List | Close the season you're in, landing on its heading |
| `Enter` | A | Season heading | Open or close it |
| Left / Right | D-pad | Manage tool row | Move along Delete all files, Rematch, Refresh from TMDB, Refresh artwork and the ID links |
| Down | D-pad | Manage tool row | Drop into the folder list |
| Right / Left | D-pad | Manage folder row | Open or close the folder — same as seasons; Right again reaches its Delete |
| Arrows | D-pad | Cast grid | Move between cast members, including the Show more button at the bottom |
| Up | D-pad | List, top row | Back up to what's above — the Manage tool row when it's showing, else the button row |
| Up | D-pad | Cast grid, top row | Back up to the button row |
| `Enter` | A | Cast member | Open their TMDB page |
| `Enter` | A | Show more button | Reveal more cast; the cursor returns to the card you came from |
| `Esc` | B | List or cast grid | Back to the Play button, from wherever you are |
| `Esc` | B | Button row | Close the detail view |

Coming back down to the list returns you to where you left off, not to the top.

### On a plan board

A plan board has three parts stacked top to bottom: the status line and verdict with their buttons, the episode grid, and the releases with the footer (Discard, Approve plan). **Up**/**Down** move between the parts; inside the grid the arrows move between episodes in every direction, and the line under the grid names the episode under the cursor and its best release. A movie plan has no grid. `Esc` / B closes the board from anywhere — while it is still searching, **Stop searching** in the footer is what stops it.

### On Search, the Watchlist and Downloads

On Search, **Up**/**Down** move between the search box, the hero and the shelves; **Left**/**Right** walk a shelf, scrolling it as you go; **Enter** / A opens the title under the cursor, and on the hero its buttons. While a search owns the page, **Down** from the box reaches the chips, then the result rows. On the Watchlist page, **Up**/**Down** walk the rows across the groups; **Enter** / A opens the title, and **Right** steps onto the row's control (Auto-grab, Tracking, On your list, Ignored), where **Enter** / A opens its choices with the cursor on the current one, **Up**/**Down** move between them and `Esc` / B closes them back onto the row. **Up** from the first row reaches the type filter and the search box; `Backspace` / Y clears the search. On Downloads, **Up**/**Down** move between the tabs and the active tab's rows — on the Release search tab, the search box and then its results; **Left**/**Right** switch tabs on the tab row; **Enter** / A opens a draft plan or a download. Inside a download's window, the cursor starts on the coverage board: **Up**/**Down** walk the season heads and episode rows, **Enter** / A opens a season or an episode's releases, **Right** steps onto an episode's swap control and **Left** back; **Down** past the board reaches the release picker or the window's buttons (Pick a different release, Search again, Cancel download), then History — its recent rows, **Show the full log** and **Show more**; `Esc` / B closes the window from anywhere. On Social's Feed, **Up**/**Down** walk the rows; **Enter** / A opens the title, and **Right** steps onto the row's List, Download and Ignore. **Up** from the first row reaches the tabs, and **Right** from the tabs reaches the Feed's scope pill (Everyone, Friends, You). After an **Ignore**, **Right** from the rows reaches the **Undo** notice while it shows. On the Friends tab, **Down** past the cards reaches the hidden people, then the form to add a friend. On a person's page, **Up**/**Down** walk the rows the same way; **Right** from the rows (or **Down** past the last) enters **Your view of** them, where **Up**/**Down** move between its controls, **Right** walks the colour swatches, and **Left** returns to the rows.

### In the title view from a row

Opening a row on the Watchlist tab, or a title on a Friends card, lands on its first action — for a title you don't own, on the chevron beside **Download**, so a stray press opens a menu rather than starting a download. **Left**/**Right** move along the row of actions — Download, the bookmark, Review, and the quiet Delete at the end. **Enter** / A on the chevron beside **Download** opens its menu (the other planning mode); on a series **Enter** / A on the scope select beside it (**First missing season**) opens the scope menu, and **Right** from the select reaches **Grab new episodes as they air** when the row shows it, where **Enter** / A flips it. The cursor moves into a menu when it opens; **Up** past its top or `Esc` / B closes the menu and puts the cursor back on the row; a second `Esc` / B closes the view. For a title you don't own, the tracking block below the row is its own region once the title is on your list: **Down** from the actions reaches it, and **Up**/**Down** move between **Track release dates** and **Auto-grab**; **Enter** / A flips the switch. The release dates beside them are a readout, not a stop. `Esc` / B closes the view and puts the cursor back on the row you opened. **Enter** / A on **Review** opens the review dialog on its verdicts; **Down** walks from them to the text box and on to Cancel and Share; **Enter** / A in the box starts typing and `Esc` / B stops; `Esc` / B anywhere else closes the dialog back onto the view, with your words kept until you Cancel.

## In mpv (during playback)

These come from mpv's stock bindings plus the features Media Centaur builds into the player: the track menu, night mode, Skip Intro and Next Episode. The built-in features load on every play from the app and need no installing; your own `~/.config/mpv/input.conf` overrides their keys. Turn one off with `~/.config/mpv/script-opts/media_centaur.conf` (`skip_intro=no`, `next_episode=no`, `track_menu=no`). If you copied the older `skip-intro.lua`, `next-episode.lua` or `track-menu.lua` into `~/.config/mpv/scripts/`, delete them or each button appears twice.

### Playback

| Key | Action |
|---|---|
| `SPACE` | Play / pause |
| `[` / `]` | Playback speed 0.9× / 1.1× |
| `Backspace` | Reset speed to 1.0× |

### Seeking

| Key | Action |
|---|---|
| `LEFT` / `RIGHT` | Seek −5s / +5s |
| `DOWN` / `UP` | Seek −30s / +30s |
| `Shift+LEFT` / `Shift+RIGHT` | Seek −1s / +1s (exact frame) |

### Volume

| Key | Action |
|---|---|
| Mouse wheel | Volume ±5 |
| `m` | Mute toggle |

### Tracks & subtitles

| Key | Action |
|---|---|
| `TAB` | Toggle the track menu (Audio, Subtitles, Sound) |
| `n` | Night mode on/off (the Sound column's first toggle) |
| `a` | Cycle audio track |
| `j` / `J` | Cycle subtitle track (forward / backward) |
| `v` | Toggle subtitle visibility |
| `z` / `Z` | Subtitle delay −0.1s / +0.1s |
| `Ctrl+Z` | Audio delay ±0.1s |

When the track menu is open: **Up/Down** to move within a column, **Left/Right** to switch columns (Audio, Subtitles, Sound), **Enter** to apply a track or flip a sound toggle, **Esc** or **Tab** to close. Sound choices are remembered per folder.

### Chapters & skip-intro

If a file has chapter markers and an intro is detected (titled `Intro`, `Opening`, `OP`, `Prologue`, etc.), a *Skip Intro* pill appears bottom-right. **Enter** skips to the next chapter. The pill auto-dismisses when the intro ends. When two intro-titled chapters follow each other (an `Opening` scene, then the `Intro` theme), the pill shows only on the second.

During a credits chapter (titled `Credits`, `End Credits`, `Outro`, etc.), a *Next Episode* pill appears in the same spot when the next episode is queued. **Enter** or a click starts it immediately; otherwise it starts on its own when the file ends. In the last 20 seconds it becomes a countdown — **Enter** plays now; exit the player as usual if you're done watching. See [Playback → Next episode](Playback#next-episode).

### Window

| Key | Action |
|---|---|
| `f` / `Enter` | Toggle fullscreen |
| `Esc` / `q` / `Q` | Quit. Media Centaur saves your position as you watch, whichever key you use |
| `<` / `>` | Previous / next playlist item |
| `s` / `S` | Screenshot (with subs) / (video only) |

## On a paired TV (during playback)

The TV app's player draws nothing of its own; the page over the video is the display, and the remote's keys drive it. The mpv bindings above do not apply on the TV, and neither does `~/.config/mpv/`. The navigation keys keep their bindings and take playback meanings; the four playback keys are their own bindings (see [During playback on a TV](#during-playback-on-a-tv) above) and can be changed at Settings → Controls on the TV.

| Key (default) | Action |
|---|---|
| `OK` (Select) | Press the Skip Intro / Next Episode button while one shows; otherwise play / pause |
| `LEFT` / `RIGHT` (Move left / right) | Seek −10s / +10s |
| `UP` / `DOWN` (Move up / down) | Seek +60s / −60s. While paused, `DOWN` moves to the **Audio, subtitles & picture** button under the seek bar (`OK` opens the track menu, `UP` comes back) |
| `Rewind` / `Fast forward` | Seek −30s / +30s |
| `Play/Pause` | Play / pause |
| `Menu` (Audio, subtitles & picture) | Open the track menu (a remote without a Menu key: pause, then `DOWN` and `OK`): **Up/Down** to choose, **Left/Right** to switch columns, **OK** applies, **Back** or **Menu** closes |
| `Back` | Close the menu if it is open; otherwise stop playback and return to the page. Position is saved as you watch |

Any key shows the title and the seek bar; they fade after four seconds. Volume is the TV's own.

Outside playback, `Back` from the main menu — or on a page without one: the pairing page, the profile picker before a profile is chosen — leaves the app, as on any Android TV app.

## Gamepad specifics

The UI accepts any XInput-compatible gamepad that the browser exposes via the Gamepad API. First button press activates gamepad mode; the on-screen focus indicator adjusts its styling accordingly.

Button mapping follows the web standard layout (Xbox-style): "A" is the bottom face button, "B" is the right face button, and so on.

Browsers do not all report a controller the same way. Chromium remaps known pads to the standard layout itself; Firefox on Linux often passes the raw device through instead, with the D-pad on an analog axis pair and Start several positions off. Media Centaur translates both, so the buttons do the same things either way — and a binding you set in one browser still works in the other.

**Controller not detected in Firefox at all?** A Firefox installed as a snap or flatpak has no access to input devices until you grant it:

```sh
sudo snap connect firefox:joystick                                   # snap
flatpak override --user --device=input org.mozilla.firefox           # flatpak
```

Restart Firefox afterwards. Press a button on the controller once the page is open — no browser reports a gamepad until it sees input from one.

**Gamepad input only reaches Media Centaur while its window has focus.** If you leave Media Centaur open on one workspace and switch to a game (or any other window) on another, your controller drives the game, not Media Centaur — even when the Media Centaur window is still visible on a second monitor. Click back into the Media Centaur window to hand the controller back to it.

## Related

- [Playback](Playback) — how resume and next-episode work.
