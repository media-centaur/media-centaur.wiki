# Installation

Media Centaur ships as a self-contained release. Erlang/Elixir are bundled — you do not need to install them yourself.

**Supported platforms:**

- **Linux x86_64 with glibc** — primary, fully supported.
- **macOS 15 or later on Apple Silicon (arm64)** — **experimental.** The build ships and the one-line installer works, but it's Linux-developer-tested only. See the dedicated **[macOS](macOS)** page for steps, the honest done/not-done list, and how to report issues.

Not built by the official release: musl (Alpine), Linux aarch64, Intel Macs, and Windows. Run those from source (see the [repository README](https://github.com/media-centaur/media-centaur#for-contributors)).

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/media-centaur/media-centaur/main/installer/install.sh | sh
```

The bootstrap script:

1. Verifies you're on Linux x86_64 (glibc).
2. Resolves the latest GitHub Release.
3. Downloads the release tarball and `SHA256SUMS`.
4. Verifies the checksum.
5. Hands off to the installer bundled inside the tarball.

The bundled installer then:

1. Stages the release at `~/.local/lib/media-centaur/releases/<version>/`.
2. Seeds `~/.config/media-centaur/media-centaur.toml` (only on first install — never overwrites your edits).
3. Generates `~/.config/media-centaur/secrets.env` with a random `SECRET_KEY_BASE` (only on first install — `chmod 0600`).
4. Installs the systemd user unit at `~/.config/systemd/user/media-centaur.service`.
5. Runs database migrations against the new release.
6. Atomically flips `~/.local/lib/media-centaur/current` to point at the new version.
7. Restarts the service if it was already running.

If migrations fail at step 5, the symlink does **not** flip. The previous install (if any) keeps serving — the new release directory is left behind for inspection.

After a first-time install, enable and start the service:

```sh
systemctl --user enable --now media-centaur.service
```

The service listens on `http://127.0.0.1:2160`.

Next: **[First Run](First-Run)**.

## System packages

Media Centaur relies on three tools being installed at the OS level:

| Tool | Purpose |
|---|---|
| **SQLite3** | Database engine |
| **mpv** | Video playback |
| **inotify-tools** | File-system watching |

Install them before running Media Centaur:

- **Arch:** `sudo pacman -S sqlite mpv inotify-tools`
- **Debian/Ubuntu:** `sudo apt install sqlite3 mpv inotify-tools`
- **Fedora:** `sudo dnf install sqlite mpv inotify-tools`

You'll also need a free [TMDB API key](https://www.themoviedb.org/settings/api) — see [TMDB API Key](TMDB-API-Key).

## Update

The easiest way to update is **from inside the app**: open **Settings → System → Update now**. Media Centaur downloads and verifies the new release, runs migrations, and restarts the service for you. This is the recommended path.

Equivalent from the command line:

```sh
~/.local/lib/media-centaur/current/bin/media-centaur-install --update
```

This resolves the latest release tag, downloads it, verifies the checksum, and runs the same atomic install flow as a fresh install.

Updates are manual by default — **Settings → System → Update now**, or the command above. Turn on **Install updates automatically** in the same card to have new releases installed in the background (it waits for playback to finish).

To install a specific version instead of latest, re-run the bootstrap with `--version`:

```sh
curl -fsSL https://raw.githubusercontent.com/media-centaur/media-centaur/main/installer/install.sh | sh -s -- --version v0.21.0
```

## Uninstall

```sh
~/.local/lib/media-centaur/current/bin/media-centaur-install --uninstall
```

This stops and disables the systemd unit, removes the install directory, and removes the unit file.

**Config and data are preserved:**

- `~/.config/media-centaur/`
- `~/.local/share/media-centaur/` (database, downloaded images)

Delete those by hand if you want a full wipe.

## Directory layout

```
~/.local/lib/media-centaur/
    releases/
        0.20.2/
            bin/media_centaur
            bin/media-centaur-install
            share/systemd/media-centaur.service
            share/defaults/media-centaur.toml
            erts-15.x/, lib/, releases/
        0.21.0/
            ...
    current -> releases/0.21.0
~/.config/media-centaur/
    media-centaur.toml
    secrets.env
~/.config/systemd/user/
    media-centaur.service   (pinned to current/, never edited per-version)
~/.local/share/media-centaur/
    database, image cache, persistent state
```

The systemd unit references `current/bin/media_centaur`, so version flips never require editing the unit. Old release directories under `releases/` are kept until you remove them by hand — useful for rolling back by changing the symlink:

```sh
ln -sfn releases/0.20.2 ~/.local/lib/media-centaur/current.new
mv -Tf ~/.local/lib/media-centaur/current.new ~/.local/lib/media-centaur/current
systemctl --user restart media-centaur.service
```
