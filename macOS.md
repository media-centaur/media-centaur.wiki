# macOS (Apple Silicon) — Experimental

Media Centaur now ships a macOS build for **Apple Silicon (arm64)**. It is
**experimental**: **we don't own a Mac**. Install, update, start and uninstall
are tested on GitHub's Apple Silicon machines, but playback and everyday use
on real hardware are not. You may be the first person to run a given part of
it.

**Linux x86_64 remains the primary, fully-supported platform.** If you want
the boring, well-trodden path, use Linux. If you're willing to hit rough
edges and tell us about them, macOS testers are exactly what this build
needs.

> 🙏 **Please report anything that doesn't work** — even small papercuts.
> [Open a `[macOS]` issue →](https://github.com/media-centaur/media-centaur/issues/new?labels=macos)
> First-hand reports are the only way the macOS path gets sharpened.

## Requirements

- A Mac with **Apple Silicon** (M1 or later). Intel Macs are not built — see
  [What's not done](#whats-not-done-yet) below.
- **macOS 15 (Sequoia) or later.** The installer stops with a message on an older version.
- **[mpv](https://mpv.io/)** — playback is handed off to mpv (same as on
  Linux). **[ffmpeg](https://ffmpeg.org/)** provides `ffprobe`, used to
  detect embedded subtitle tracks.

  ```sh
  brew install mpv ffmpeg
  ```

`curl`, `tar`, and `shasum` ship with macOS, so no other prerequisites are
needed for the installer itself.

## Install

The same one-line installer as Linux — it detects Apple Silicon and pulls the
`darwin-arm64` build:

```sh
curl -fsSL https://raw.githubusercontent.com/media-centaur/media-centaur/main/installer/install.sh | sh
```

It will:

1. Download and checksum-verify the `darwin-arm64` release tarball.
2. Stage it under `~/.local/lib/media-centaur/releases/<version>/` and flip the
   `current` symlink.
3. Seed `~/.config/media-centaur/media-centaur.toml` + a random
   `SECRET_KEY_BASE` (first install only).
4. Install a **launchd** user agent (the macOS analog of the Linux systemd
   unit) and start it.

Run it as yourself, without `sudo`. Media Centaur installs into your home
folder and runs as your user, and the installer stops if it is run as root.

When it finishes, open **http://localhost:2160**.

Updates afterward use the same path as Linux: **Settings → System → Update
now**. Before 1.60.3, an update on a Mac reported the new version but kept
running the old one; updating once to 1.60.3 or later fixes that. From version
1.60.0 or earlier, update from the terminal instead, because those versions
can't start the in-app update on macOS:

```sh
~/.local/lib/media-centaur/current/bin/media-centaur-install --update
```

## Install or update stopped at "Bootstrap failed: 5: Input/output error"

Installers before 1.60.1 disabled the launchd agent and then failed to load
it. On 1.60.1, installing again over a running app, or **Settings → System →
Update now**, failed the same way. Either way the app is installed, but it
isn't running. Install again with the current installer, without `sudo`:

```sh
curl -fsSL https://raw.githubusercontent.com/media-centaur/media-centaur/main/installer/install.sh | sh
```

If you ran an earlier install with `sudo`, part of the install is owned by
root and the new install can't replace it. Give it back to your user first:

```sh
sudo chown -R "$(id -un):staff" ~/.local/lib/media-centaur
```

## What works

Everything below has a macOS implementation and passes CI on a GitHub macOS
runner with warnings-as-errors:

- The **`darwin-arm64` release** is built on every version tag, alongside the
  Linux build.
- **Autostart via launchd** — install/uninstall manage a user agent, mirroring
  the Linux systemd contract.
- **In-app self-update** — download, verify, migrate, and atomic symlink flip,
  same as Linux.
- The **platform seams** (autostart, drive/disk detection, log source, release
  artifact resolution, and the rest) each have a macOS implementation; the app
  picks the right one at runtime by OS.

## What's not done yet

Honest gaps — this is why it's labelled experimental:

- **No real-hardware testing.** Install, update, start and uninstall run on
  GitHub's Apple Silicon machines, which have no screen, media or mpv.
  Playback and everyday use on an actual Mac are unverified. **This is the big
  one** — the most useful thing you can report is simply *whether install →
  first run → playback → update works end to end.*
- **Intel Macs are not built.** Only Apple Silicon (`arm64`). The installer
  refuses to run on Intel rather than install a broken build.
- **Not code-signed or notarized.** Distribution polish is out of scope for
  now. macOS Gatekeeper may warn about or block the unsigned binaries on first
  launch; you may need to allow them under **System Settings → Privacy &
  Security**, or clear the quarantine attribute. If you hit this, please note
  exactly what macOS showed you in your issue.
- **Fancy installers (DMG, etc.)** — not planned. Install is the shell
  one-liner above.

## How to help

When something breaks, an issue with this is gold:

- Your macOS version and chip (e.g. *macOS 15.3, M2*).
- What you ran and what happened (copy the terminal output, or the in-app
  logs — open a subsystem on **Status**, or go to `/console`).
- Whether it's install, first run, playback (mpv), or update.

👉 [Open a `[macOS]` issue](https://github.com/media-centaur/media-centaur/issues/new?labels=macos)

## Uninstall

```sh
~/.local/lib/media-centaur/current/bin/media-centaur-install --uninstall
```

Removes the app, the launchd agent, and the symlink. Your config, library
database, and image cache are preserved (the command prints where they live if
you want a full wipe).
