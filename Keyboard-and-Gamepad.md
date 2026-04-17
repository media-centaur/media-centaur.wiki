# Keyboard & Gamepad

Media Centarr's UI is couch-first — every screen can be fully driven from a keyboard or a gamepad, and both are supported simultaneously (pick up whichever is closer).

## Universal remotes count as keyboards

Most universal remotes can send keyboard events to the PC, either natively over Bluetooth (e.g. a Harmony paired as a Bluetooth keyboard) or via a receiver like [Flirc USB](https://flirc.tv/), which translates IR button presses into standard keystrokes. Anything that arrives as a keyboard event — from a $15 Flirc dongle to a $200 Harmony setup — drives Media Centarr exactly the same way as a keyboard plugged into the USB port.

In practice, this means you can sit on the couch with whatever remote you already own, program your preferred buttons to the keys below (arrow keys, Enter, Backspace, Space, `, etc.), and never touch the machine running Media Centarr.

## In the browser UI

### Navigation

| Keyboard | Gamepad | Action |
|---|---|---|
| Arrow keys | D-pad / Left stick | Move focus |
| `Enter` | A | Activate (open, play) |
| `Backspace` / `Esc` | B | Back / close modal |
| `Tab` / `Shift+Tab` | — | Walk focus through the page (web default) |
| `/` | — | Focus search |
| `` ` `` | — | Toggle the Console drawer |

### Context-specific

| Keyboard | Gamepad | Action |
|---|---|---|
| `Enter` on a card | A on a card | Open entity page (or Play if it's the resume action) |
| `Space` on a card | Y on a card | Play directly (skip the entity page) |
| `R` on a card | X on a card | Mark watched / unwatched toggle |

The focus context is aware of which page you're on — the input system's nav graph routes the key/button to the right behaviour for that screen.

## In mpv (during playback)

These come from the stock mpv configuration plus a small couch-mode layer shipped by Media Centarr.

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
| `TAB` | Toggle audio/subtitle track menu |
| `a` | Cycle audio track |
| `j` / `J` | Cycle subtitle track (forward / backward) |
| `v` | Toggle subtitle visibility |
| `z` / `Z` | Subtitle delay −0.1s / +0.1s |
| `Ctrl+Z` | Audio delay ±0.1s |

When the track menu is open: **Up/Down** to move within a column, **Left/Right** to switch columns (Audio ↔ Subtitles), **Enter** to apply, **Esc** or **Tab** to close.

### Chapters & skip-intro

If a file has chapter markers and an intro is detected (titled `Intro`, `Opening`, `OP`, `Prologue`, etc.), a *Skip Intro* pill appears bottom-right. **Enter** skips to the next chapter. The pill auto-dismisses when the intro ends.

### Window

| Key | Action |
|---|---|
| `f` / `Enter` | Toggle fullscreen |
| `Esc` / `Q` | Quit **and save position** |
| `q` | Quit **without saving** position |
| `<` / `>` | Previous / next playlist item |
| `s` / `S` | Screenshot (with subs) / (video only) |

## Gamepad specifics

The UI accepts any XInput-compatible gamepad that the browser exposes via the Gamepad API. First button press activates gamepad mode; the on-screen focus indicator adjusts its styling accordingly.

Gamepad button mapping follows the web standard layout (Xbox-style). "A" is the bottom face button, "B" is the right face button, etc.

## Related

- [Playback](Playback) — how resume and next-episode work.
- [Keyboard Shortcuts](Keyboard-Shortcuts) — quick cheat sheet.
